---
title: "Zweb 个人博客部署记录：从本地构建到 Alibaba Cloud Linux"
description: 记录使用 Vue 3、Spring Boot、SQLite 和 Nginx，将个人博客部署到 2 核 1G 阿里云服务器的过程。
date: 2026-12-31T15:00:00+08:00
image: 1.webp
math:
license:
categories:
    - 技术相关
comments: true
draft: false
build:
    list: always
---

## 前言

阿里云有一个免费使用的2核1g的服务器，可以使用一个月，之前部署使用docker，而且基本都是使用虚拟机，加上我有一个个人网站一直没有部署，忽然觉得可以用来学习一下啊服务器的部署以及远程服务器的使用。

这个项目的前端使用 Vue 3 和 Vite，后端使用 Spring Boot，数据保存到 SQLite。服务器是一台 2 核 1G 的 Alibaba Cloud Linux 3，目标是在资源有限的情况下，让网站能够稳定运行，也方便以后继续更新。

这篇文章记录从本地构建、上传文件，到配置 Java、systemd、Nginx 和 SQLite 的完整过程。文章中的密码不会写进命令，服务器 IP 也使用占位符，实际操作时需要替换成自己的值。

项目由两个部分组成：

| 部分     | 技术                       | 作用                               |
| -------- | -------------------------- | ---------------------------------- |
| frontend | Vue 3、Vite                | 展示首页、文章详情和管理员页面     |
| backend  | Spring Boot、Maven、SQLite | 提供 API、登录、内容管理和文章同步 |

## 在本地构建前后端

服务器只有 1GB 内存，所以没有在服务器上安装 Node.js 和 Maven 进行编译，而是在 Windows 电脑上完成构建。

先构建 Spring Boot 后端：

~~~powershell
mvn -f backend/pom.xml clean package
~~~

再安装前端依赖并构建 Vue 页面：

~~~powershell
npm --prefix frontend ci
npm --prefix frontend run build
~~~

构建完成后需要上传的内容是：

~~~text
backend/target/zweb-1.0.jar
frontend/dist/
zweb.sqlite
~~~

如果已经在后台上传过头像，还需要一起保存 uploads/avatars/。

这里的 zweb.sqlite 是已有文章和管理员账号所在的数据库。第一次部署可以上传它，后续更新程序时不能用新的空数据库覆盖服务器上的文件。

## 安装服务器运行环境

我的服务器系统不是 Ubuntu，而是 Alibaba Cloud Linux 3。它使用 dnf 或 yum，不能使用 apt。

~~~bash
sudo dnf install -y nginx sqlite java-17-openjdk-headless
~~~

这里安装java17

安装后检查版本：

~~~bash
java -version
nginx -v
sqlite3 --version
~~~

如果执行 Nginx 安装时出现 All matches were filtered out by exclude filtering，可以临时绕过排除规则：

~~~bash
sudo dnf --disableexcludes=all install -y nginx
~~~

## 准备程序目录

让程序、数据和上传文件分开保存。这样更新 JAR 时不会覆盖数据库。

~~~bash
sudo useradd --system --home /srv/zweb --shell /sbin/nologin zweb

sudo mkdir -p /srv/zweb/releases/001/frontend
sudo mkdir -p /srv/zweb/shared/uploads/avatars
sudo chown -R zweb:zweb /srv/zweb
~~~

版本目录只保存程序：

~~~text
/srv/zweb/releases/001/zweb.jar
/srv/zweb/releases/001/frontend/
~~~

共享目录保存需要长期保留的数据：

~~~text
/srv/zweb/shared/zweb.sqlite
/srv/zweb/shared/uploads/avatars/
~~~

除了使用scp，我更喜欢使用finalshell这种远程连接软件，之前使用该软件连接过虚拟机，所以还是比较熟悉的。

上传文件后复制到服务器：

~~~bash
sudo cp /root/tmp/zweb-1.0.jar /srv/zweb/releases/001/zweb.jar
sudo cp -r /root/tmp/frontend-dist/* /srv/zweb/releases/001/frontend/
sudo cp /root/tmp/zweb.sqlite /srv/zweb/shared/zweb.sqlite
sudo ln -sfn /srv/zweb/releases/001 /srv/zweb/current
sudo chown -R zweb:zweb /srv/zweb
~~~

我曾经把文件上传到了 /root/tmp，但命令写成了 /tmp，因此出现了找不到 JAR 文件的错误。遇到类似问题时，可以用下面的命令确认文件实际位置：

~~~bash
sudo find / -name "zweb-1.0.jar" 2>/dev/null
~~~

## 配置 Spring Boot 环境变量

创建配置文件：

~~~bash
sudo mkdir -p /etc/zweb
sudo nano /etc/zweb/zweb.env
~~~

内容如下：

~~~ini
ZWEB_DB=/srv/zweb/shared/zweb.sqlite
ZWEB_AVATAR_DIR=/srv/zweb/shared/uploads/avatars
ZWEB_ADDR=127.0.0.1
SERVER_PORT=8080
ZWEB_SYNC_DELAY_MS=3600000
~~~

第一次使用空数据库启动时，需要临时增加 ZWEB_PASSWORD 和 ZWEB_DEMO。首次启动成功后，应当删除这两行，再重启服务。已经有管理员账号的数据库不需要设置 ZWEB_PASSWORD。

## 使用 systemd 管理后端

创建服务文件：

~~~bash
sudo nano /etc/systemd/system/zweb.service
~~~

内容如下：

~~~ini
[Unit]
Description=Zweb Spring Boot Backend
After=network.target

[Service]
User=zweb
Group=zweb
WorkingDirectory=/srv/zweb/current
EnvironmentFile=/etc/zweb/zweb.env
ExecStart=/usr/bin/java -Xms96m -Xmx192m -jar /srv/zweb/current/zweb.jar
Restart=on-failure
RestartSec=5
SuccessExitStatus=143

[Install]
WantedBy=multi-user.target
~~~

这是一份systemd服务配置文件，让Linux把Zweb当作系统服务管理，不需要每次手动执行java命令

加载并启动：

~~~bash
sudo systemctl daemon-reload
sudo systemctl enable --now zweb
sudo systemctl status zweb --no-pager -l
~~~

这三条指令让systend读取服务配置，设置开机启动并检查运行状态

后端只监听本机的 8080 端口：

~~~bash
curl http://127.0.0.1:8080/api/content
~~~

配置过程中有一次服务启动失败，日志中的关键原因是环境文件不存在。systemd 显示 resources 时，不一定是内存不足，也可能是环境文件、JAR 路径或权限有问题。可以使用下面的命令查看真正原因：

~~~bash
sudo journalctl -u zweb.service -n 100 --no-pager
~~~

## 配置 Nginx

Nginx 负责提供 Vue 静态文件，并把 /api 请求转发给 Spring Boot。

~~~bash
sudo nano /etc/nginx/conf.d/zweb.conf
~~~

配置内容：

~~~nginx
server {
    listen 80;
    server_name _;

    root /srv/zweb/current/frontend;
    index index.html;

    client_max_body_size 3m;

    location /api/ {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
~~~

检查并重启：

~~~bash
sudo nginx -t
sudo systemctl enable nginx
sudo systemctl restart nginx
~~~

测试：

~~~bash
curl http://127.0.0.1/
curl http://127.0.0.1/api/content
~~~

如果访问页面时出现 Nginx 默认欢迎页，说明默认配置与 zweb.conf 冲突，需要检查：

~~~bash
sudo grep -Rni "server_name _" /etc/nginx
~~~

## HTTP 和 HTTPS

第一次测试时使用 http://服务器公网IP/，不能直接使用 https://服务器公网IP/，因为这时还没有配置 443 端口和证书。使用域名后，再申请 HTTPS 证书，并将阿里云安全组的 443 端口打开。

阿里云安全组至少需要允许 TCP 22、TCP 80 和 TCP 443。8080 不需要开放到公网，因为 Spring Boot 只监听 127.0.0.1:8080。

服务器上的 firewalld 如果没有运行，firewall-cmd 会提示 FirewallD is not running。这不代表 Nginx 配置错误，此时主要检查阿里云安全组和 Nginx 的监听状态：

~~~bash
sudo ss -lntp | grep -E ':80|:8080'
~~~

## 数据保存与备份

文章、项目、页面、管理员账号和 GitHub 文章缓存都保存在 /srv/zweb/shared/zweb.sqlite。头像文件保存在 /srv/zweb/shared/uploads/avatars/。

部署新版本前先备份数据库：

~~~bash
sudo mkdir -p /srv/zweb/backups

sudo -u zweb sqlite3 /srv/zweb/shared/zweb.sqlite \
  ".backup '/srv/zweb/backups/zweb-$(date +%Y%m%d-%H%M%S).sqlite'"
~~~

备份头像目录：

~~~bash
sudo tar -czf /srv/zweb/backups/avatars-$(date +%Y%m%d-%H%M%S).tar.gz \
  -C /srv/zweb/shared/uploads avatars
~~~

后续更新程序时只复制新的 JAR 和前端文件，不要再次复制新的 zweb.sqlite。

## 后续更新

本地修改代码后重新构建：

~~~powershell
mvn -f backend/pom.xml clean package
npm --prefix frontend run build
~~~

在服务器上创建新版本：

~~~bash
sudo mkdir -p /srv/zweb/releases/002/frontend
sudo cp /root/tmp/zweb-1.0.jar /srv/zweb/releases/002/zweb.jar
sudo cp -r /root/tmp/frontend-dist/* /srv/zweb/releases/002/frontend/
~~~

切换版本并重启：

~~~bash
sudo ln -sfn /srv/zweb/releases/002 /srv/zweb/current
sudo chown -R zweb:zweb /srv/zweb/releases/002
sudo systemctl restart zweb
sudo nginx -t
sudo systemctl reload nginx
~~~

如果新版本出现问题，可以切回旧版本：

~~~bash
sudo ln -sfn /srv/zweb/releases/001 /srv/zweb/current
sudo systemctl restart zweb
~~~

日常写文章不需要重新部署，直接在 /admin 后台发布即可。只有前端、后端代码或数据库结构发生变化时才需要发布新版本。

## 总结

这次部署中比较重要的经验有三点：

1. 低配置服务器不要在服务器上编译前端和后端，先在本地构建再上传。
2. 程序版本和持久化数据要分开保存，数据库和头像目录不能随着版本更新被覆盖。
3. 排查启动问题时先看 systemctl status 和 journalctl 的完整日志，不要只根据 resources 判断是内存不足。

最终的请求链路是：

~~~text
浏览器
  ↓
Nginx: 80
  ├── Vue 静态文件
  └── /api → Spring Boot: 127.0.0.1:8080 → SQLite
~~~



---

## 扩充内容：更新版本中所遇到的问题

我一开始觉得更新版本应该不是什么特别困难的事，但是实际做的时候还是遇到了一些问题

这次更新版本时遇到过一次 Nginx `500 Internal Server Error`。最后确认并不是磁盘空间不足，也不是 `nginx -t` 语法错误，而是新版本目录中的文件没有准备完整，Nginx 的前端根目录也没有指向实际存在的 `index.html`。

### 1. `current` 是软链接，不需要重复复制

服务器使用版本目录保存不同发布版本：

~~~text
/srv/zweb/releases/001
/srv/zweb/releases/002
/srv/zweb/current -> /srv/zweb/releases/002
~~~

切换版本时只需要修改软链接：

~~~bash
sudo ln -sfn /srv/zweb/releases/002 /srv/zweb/current
~~~

`/srv/zweb/current` 不是一份独立的文件副本。只要 `releases/002` 中有正确文件，就可以通过 `current` 访问同一份内容。可以使用下面的命令确认实际目录：

~~~bash
readlink -f /srv/zweb/current
ls -lah /srv/zweb/current
~~~

### 2. Nginx 500 的实际原因

当浏览器显示 `500 Internal Server Error` 时，先查看 Nginx 错误日志：

~~~bash
sudo tail -n 100 /var/log/nginx/error.log
~~~

如果看到下面的错误：

~~~text
rewrite or internal redirection cycle while internally redirecting to "/index.html"
~~~

通常说明 `try_files` 找不到 `index.html`，然后不断回退到同一个不存在的文件。Nginx 配置中的 `root` 必须和前端构建产物所在目录一致：

~~~nginx
root /srv/zweb/current/frontend-dist;
index index.html;

location / {
    try_files $uri $uri/ /index.html;
}
~~~

修改后先确认文件存在：

~~~bash
ls -lh /srv/zweb/current/frontend-dist/index.html
~~~

再检查并重新加载 Nginx：

~~~bash
sudo nginx -t
sudo systemctl reload nginx
curl -I http://127.0.0.1/
~~~

### 3. 后端启动失败要单独排查

Nginx 负责静态页面和反向代理，Spring Boot 仍然必须正常监听 `127.0.0.1:8080`。如果下面的请求失败，说明后端还没有启动成功：

~~~bash
sudo systemctl status zweb --no-pager -l
curl -i http://127.0.0.1:8080/api/content
~~~

此时要查看完整的 systemd 日志，而不是只看 `systemctl status` 中的简略信息：

~~~bash
sudo journalctl -u zweb -n 100 --no-pager -o cat
~~~

确认 JAR 和权限后再重启：

~~~bash
sudo ls -lh /srv/zweb/current/zweb.jar
sudo chown -R zweb:zweb /srv/zweb/releases/002
sudo systemctl restart zweb
~~~

我把主机上的资源上传到服务器的时候，jar包的名称是zweb-v1.0，但是没有改名字，我把srv目录下的包删了之后想要重新把主机的资源下载到服务器上，但是遇到了这样一个问题：

    我使用finalshell连接的时候查看下载速度发现下载速度并不为，但是我使用finalshell
    拖动下载的时候发现：下载速度一直卡在零，这导致我的主机资源无法下载到服务器上
    后面解决方法是：我使用了powershell，直接建立连接传的数据。
    不过每个版本都要30-40mb，以后可能会考虑删减文件夹来保持服务器空间足够

### 4. `conflicting server name "_"` 的处理

下面的警告表示多个 Nginx 配置都使用了 `server_name _`：

~~~text
conflicting server name "_" on 0.0.0.0:80, ignored
~~~

它不一定会直接造成 500，但可能导致请求被错误的 server 块处理。可以查找重复配置：

~~~bash
sudo grep -Rni "server_name _" /etc/nginx
~~~

最终只保留一个默认的 80 端口 server 配置，并确保它同时包含：

- `root /srv/zweb/current/frontend-dist;`
- `/api/` 到 `127.0.0.1:8080` 的反向代理
- `/` 到 `/index.html` 的前端回退

这部分问题在于nginx发现了有多个配置文件同时声明了listen 80、server_name _



这次问题的排查顺序可以总结为：先确认 `current` 指向哪个版本，再确认 JAR 和 `index.html` 是否存在，随后分别检查 Spring Boot 的 8080 端口和 Nginx 的 80 端口，最后查看 Nginx 错误日志定位配置问题。
