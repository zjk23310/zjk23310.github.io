---
title: "Docker 实战问题：镜像拉取超时、离线导入与虚拟机磁盘扩容"
description: 记录在 Windows 和 Linux 虚拟机中部署项目时，排查 Docker Hub 连接超时、迁移 Canal 镜像及扩容 XFS 根分区的过程。
date: 2026-12-18T23:53:08+08:00
image: 封面.webp
categories:
    - 技术相关
comments: true
draft: false
build:
    list: always
---

## 前言

最近在 Linux 虚拟机中部署项目的时候遇到了一些问题，我觉得这些问题非常有趣，之前也有过类似的经历但是完全没有总结，导致遇到这种问题还是需要询问AI，所以想要写一篇博客讲解一下自己需要的问题以及解决的思路。项目使用 Docker Compose 管理 MySQL、Redis、Kafka、RocketMQ、Canal、Java 和 Nginx 等服务，本来以为执行一条启动命令后，就可以通过 Windows 浏览器访问虚拟机里的网页。

实际部署时连续遇到了几个问题。先是 Docker Hub 连接超时，Canal 镜像始终没能拉取完整。后来在 Windows 的 Docker Desktop 中下载镜像，再传给虚拟机导入，又遇到了磁盘空间不足。最后扩容虚拟磁盘和 XFS 根分区，才成功导入镜像。

这篇文章记录当时的排查过程。本文中的 IP、路径和磁盘设备名来自我的环境，其他机器操作前要先确认自己的配置。

**tips:**如果你对docker不了解，并且想要学习docker或者其他有关java或agent开发的知识可以了解一下下面这个仓库：[作者的Java和Agent等开发知识](https://github.com/zjk23310/Java-AgentStudy)

## 环境与项目结构

我的电脑运行 Windows，Linux 系统安装在 VMware 虚拟机中。虚拟机使用的地址为 `192.168.100.135`，网关和 DNS 均为 `192.168.100.2`。这些地址由实际虚拟网络决定，并不是所有人的虚拟机都一样。

项目的开发环境由 `dev/docker-compose.yml` 定义，其中主要服务如下。

| 服务                    | 作用                                                  |
| ----------------------- | ----------------------------------------------------- |
| `web`                   | 使用 Nginx 提供前端页面，并将 `/api/` 请求转发给 Java |
| `java`                  | 使用 Maven 容器编译并启动 Spring Boot 项目            |
| `mysql`                 | 保存业务数据，首次初始化时导入项目 SQL                |
| `redis`                 | 支持缓存、登录、签到和秒杀等功能                      |
| `memcached`             | 作为多级缓存中的一层                                  |
| `canal`                 | 读取 MySQL binlog，辅助处理数据库变更和缓存同步       |
| `rocketmq`              | 处理业务消息和订单到期消息                            |
| `kafka`                 | 处理店铺行为分析消息                                  |
| `mq-init`、`kafka-init` | 创建对应的消息主题，成功执行后退出                    |

Compose 中 MySQL 的首次初始化由 `src/main/resources/db/hmdp.sql` 和 `dev/mysql/02-canal.sql` 完成，Java 启动时还会运行 Flyway 迁移。MySQL、Redis 等数据保存在 Docker 数据卷中，因此重复启动不等于重新导入数据库。

## 问题一：启动时拉取镜像超时

在 Linux 虚拟机中进入项目目录，执行：

```bash
docker compose -f dev/docker-compose.yml up -d
```

一段时间后，终端出现以下错误：

```text
Get "https://registry-1.docker.io/v2/":
context deadline exceeded (Client.Timeout exceeded while awaiting headers)
```

执行 `docker compose -f dev/docker-compose.yml ps -a` 后，最初只显示表头，没有项目容器。此时访问网页肯定无法成功，因为镜像拉取失败，启动过程尚未走完。

后来重新执行 `pull` 和 `up -d`，发现大部分镜像已经显示 `Pulled`，只有 Canal 还停留在下载或解压过程中。Canal 的下载进度接近 804 MB，但仍会在最后报连接超时。

### 重试会不会重新下载

一些Docker镜像层在下载的时候已经显示完成，但是总体失败之后重新下载会发现这些已经重新下载的镜像层仍然需要重新下载。我记得docker是可以复用已经下载的镜像的？于是我开始思考如果整体镜像下载失败，是否会复用整体镜像中的一些镜像层？

**我们知道**：镜像是按层下载和处理的。已经完整保存在本地的层通常可以复用，尚未完成下载、解压或登记的层则可能在重试时重新处理。因此进度条接近 100% 并不意味着整个镜像已经可以使用。那么搜索相关知识得到下面的**回答**：镜像整体拉取失败，本次已下载的层不一定会保留。Docker CLI 的一个讨论提到，传统的 graphdriver 镜像存储方式不会专门缓存未完成的拉取，而 containerd 镜像存储可以保留已经下载的内容。具体行为还可能随版本、失败方式和缓存清理而变化。

## 问题二：排查虚拟机与 Docker Hub 的连接

先在虚拟机执行：

```bash
curl -I --connect-timeout 10 https://registry-1.docker.io/v2/
curl -4 -I --connect-timeout 10 https://registry-1.docker.io/v2/
```

`curl` 是一个**通过网络向服务器发送请求，并查看服务器响应**的命令行工具。（一些系统的发行版可能会预装，如果没有的话可以通过相应系统的包管理工具下载）

第一次尝试连接 IPv6 地址时提示网络不可达，强制 IPv4 后也连接超时。访问 Registry 的 `/v2/` 接口时，如果能正常收到 `401 Unauthorized`，通常说明已经建立 HTTPS 连接并收到了认证挑战。我的环境两次都没有收到这个响应。

接着查看网卡、路由和 DNS：

```bash
ip -4 addr
ip route
cat /etc/resolv.conf
getent ahostsv4 registry-1.docker.io
```

虚拟机网卡 `ens33` 的地址为 `192.168.100.135/24`，默认路由指向 `192.168.100.2`，DNS 也由该地址提供。作为对照，访问百度成功：

```bash
curl -4 -I --connect-timeout 10 https://www.baidu.com/
```

这说明虚拟机具备基本的 IPv4 上网能力，但不能说明 Docker Hub 的 DNS 和网络路径一定正常。

### 排查 DNS 解析

镜像下载一直超时，我怀疑虚拟机在查找 Docker Hub 的服务器地址时出了问题。当时 `registry-1.docker.io` 被解析为 `31.13.90.19`，这个地址属于 Meta 的网络，作为 Docker Hub 的查询结果比较可疑。

我先检查了 `/etc/hosts`，没有发现手动指定 Docker Hub 地址的配置：

```bash
grep -n 'docker.io' /etc/hosts
```

接着，我换用另一个 DNS 服务器查询：

```bash
nslookup registry-1.docker.io 223.5.5.5
```

这次查到了不同的 IPv4 地址 `184.173.136.86`。我用 `curl` 临时指定这个地址进行连接测试，结果仍然超时。下面的命令只影响这一次请求，没有修改系统 DNS 或 `/etc/hosts`：

```bash
curl -4 -I --noproxy '*' --connect-timeout 10 \
  --resolve registry-1.docker.io:443:184.173.136.86 \
  https://registry-1.docker.io/v2/
```

**排查结果**：换一个地址测试后仍然无法直接连接，暂时无法确定 DNS 是不是导致下载失败的原因。后来我通过 Windows 下载镜像，再传到虚拟机中导入。

这里还有一个疑问：既然我用 IPv4 测试 Docker Hub 时会超时，为什么之前执行 `docker compose -f dev/docker-compose.yml up -d` 时，仍然能看到镜像层下载？

两者并不矛盾。`curl` 只能说明**执行测试的那个时刻**，那一次到指定地址的连接超时。拉取镜像会涉及认证、镜像信息和多个镜像层的请求，连接可能时通时不通，也可能访问不同的服务地址。因此，部分层能下载，另一次请求仍可能超时。

另外，`curl` 由当前终端发起，而 Compose 会让 Docker 守护进程拉取镜像。两者可能使用不同的代理或镜像源配置，但我当时没有确认 Docker 守护进程是否配置了这些选项。下载输出中的 `Already exists` 还表示该层已经存在于本地，未必进行了新的下载。

从当时的日志可以确认，部分镜像层的下载确实有进展，之后访问 Registry 的请求超时。至于是哪一环造成网络不稳定，仅凭这几次测试还不能确定。

### Windows VPN 会影响虚拟机吗

因为 Windows 开着 VPN，我怀疑虚拟机流量没有经过同一条代理或 VPN 路径。VMware NAT、宿主机 VPN 和应用级代理之间的关系取决于实际配置，不能仅凭“宿主机开了 VPN”判断虚拟机也在使用它。

我在 Windows PowerShell 中测试：

```powershell
curl.exe -4 -I --connect-timeout 10 https://registry-1.docker.io/v2/
```

**这条命令同样超时**。于是可以确认 Windows 终端的这次直接请求也未成功，但无法仅凭它确定 VPN 是否接管了 Docker Desktop 的流量。若代理软件提供 HTTP 代理端口，可以指定实际端口做对照测试：

```powershell
# 7890 只是示例，请替换为实际 HTTP 或混合代理端口
curl.exe -I --connect-timeout 10 --proxy http://127.0.0.1:7890 https://registry-1.docker.io/v2/
```

这里 `127.0.0.1` 指 Windows 自己。如果从 Linux 虚拟机连接 Windows 上的代理，应使用虚拟机能够到达的 Windows 地址，并确认代理允许该连接。Docker 守护进程也有自己的代理配置，不能假设命令行 `curl` 的代理设置会自动作用于 `docker pull`。

## 解决方法：通过 Windows 导出镜像，再导入虚拟机

既然虚拟机反复拉取 Canal 超时，我在 Windows 安装 Docker Desktop，选择当前用户安装和 WSL 2 后端。安装完成并启动 Docker Desktop 后，在 Windows PowerShell 检查：

```powershell
docker version
```

确认输出中同时有 Client 和 Server 信息，再拉取与项目配置一致的镜像：

```powershell
docker pull --platform linux/amd64 canal/canal-server:v1.1.8
```

Windows 上同样需要可用的 Docker Hub 网络连接。Docker Desktop 本身不会自动解决所有网络问题。镜像拉取成功后，将其导出：

```powershell
docker save -o canal-1.1.8.tar canal/canal-server:v1.1.8
Get-Item .\canal-1.1.8.tar
```

通过 SCP 将文件发送到虚拟机：

```powershell
scp .\canal-1.1.8.tar root@192.168.100.135:/root/
```

第一次连接时需要核对并确认虚拟机的 SSH 主机指纹，再按提示输入 Linux 用户密码。实际使用时，把 IP、用户名和目标目录换成自己的配置。也可以使用其他已经配置好的文件传输方式。

然后在 Linux 虚拟机中导入：

```bash
docker load -i /root/canal-1.1.8.tar
```

到这里又出现了新的错误。

## 解决方法二：在 Linux 中单独拉取镜像

通过 Windows 导出镜像并导入虚拟机是我当时采用的办法。项目启动后，我又做了一次测试：移除本地的 Canal 镜像，再在 Linux 虚拟机里单独执行：

```bash
docker pull --platform linux/amd64 canal/canal-server:v1.1.8
```

![](在虚拟机使用pull.webp)

这次各镜像层显示 `Pull complete`，最后输出：

```text
Status: Downloaded newer image for canal/canal-server:v1.1.8
```

这说明**后来的这次单独拉取成功了**。它与之前出现的 `Image is up to date` 不同。后者表示 Docker 检查后发现本地镜像已是对应版本，不能说明重新下载了完整镜像。

需要注意的是，这次重新拉取发生在前面的离线导入和项目启动之后，并不能证明在最初下载失败的那个时刻，单独执行同一条命令也一定能成功。

### 为什么 Compose 当时失败，单独拉取后来却成功了

根据现有记录，还不能确定唯一原因。有几种可能性：

1. **网络状况发生了变化。** 两次测试发生在不同时刻。之前曾多次遇到 Docker Hub 连接超时，后来单独拉取成功，网络或 DNS 路径可能已经变化，但没有同步记录两次的网络状态，无法确定是哪一项变化。（但是在windows可以单独拉取，并且在windows中也出现了无法访问上文中提到的https://registry-1.docker.io/v2/，所以我认为应该不是网络状况的问题，我更偏向于<span style="color:#e64340">第二点</span>）
2. **两次需要处理的任务量不同。** `docker compose ... up -d` 需要准备配置中多个服务的镜像，并启动依赖。在我拉取的时候我也看到了下载的过程，一些层次镜像实际上是处于从0到下载完成的过程的。`docker pull` 只针对指定的 Canal 镜像。任务数量不同可能影响慢网络下的体验，但这不意味着 Compose 不能拉取 Canal，也不能据此认定并发就是本次失败的原因。
3. **本地已有的数据可能影响结果。** Docker 可以复用已经保留下来的镜像层。删除镜像后，其他镜像共用的层或存储中仍保留的数据可能继续存在。截图显示这次各层都已完成处理，但没有记录每层的网络传输量，不能仅凭 `Pull complete` 判断是否每一层都从网络重新下载。

Docker 官方文档也提到，守护进程默认会并发下载镜像层，带宽较低时可能影响下载，具体仍要结合实际日志判断。[Docker pull 文档](https://docs.docker.com/reference/cli/docker/image/pull/)

因此，遇到 Compose 拉取失败时，<span style="color:#e64340">可以先针对具体失败的镜像单独尝试 docker pull，便于观察错误。</span>如果单独拉取仍然超时，再考虑网络排查或离线迁移。

## 问题三：导入镜像时磁盘空间不足

`docker load` 的输出如下：

```text
write /blobs/sha256/...: no space left on device
```

我先查看分区、inode 和 Docker 目录：

```bash
df -h
df -i
docker info --format '{{.DockerRootDir}}'
df -h "$(docker info --format '{{.DockerRootDir}}')"
ls -lh /root/canal-1.1.8.tar
docker system df
```

结果显示，根分区 `/dev/sda3` 总共约 12 GB，已用 11 GB，只剩 448 MB。Docker 数据目录 `/var/lib/docker` 和传入的 tar 文件都在这个分区。tar 文件约 768 MB，而 Docker 导入时还要写入和解压镜像数据，因此仅仅能把 tar 文件传进来，还不代表剩余空间足够导入。

至于出现这个问题的原因则是因为我在创建CentOS7虚拟机的时候分配的存储空间是12GB，在部署该项目之前我的面试平台项目（[基于SpringBoot结合SpringAI的一个简历评估、模拟面试平台](https://github.com/zjk23310/interview-guide)）也在这里进行了部署。

`df -i` 显示根分区 inode 使用率约 20%，因此这次主要问题是容量不足。`docker system df` 虽然列出了可回收镜像空间，但其中可能包括稍后还要用的项目镜像。我选择扩容磁盘，并保留 tar 文件，避免重新传输。

## 解决方法：扩容 VMware 磁盘和 XFS 根分区

这里记录的是我自己的分区布局。修改分区有数据风险，操作前应该备份重要数据，并根据实际设备名和分区布局决定命令。不要直接把其他机器的设备名套用到自己的系统。

检查分区和文件系统：

```bash
lsblk -f
df -Th /
```

我的 Linux 根分区是 `/dev/sda3`，文件系统为 XFS。先正常关闭虚拟机，在 VMware 的虚拟机设置中将磁盘从约 13 GB 扩展到 30 GB，再启动虚拟机。

启动后检查：

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT
```

这时 `sda` 已显示 30 GB，但 `sda3` 还是约 11.4 GB。扩大虚拟磁盘只增加了磁盘可用容量，Linux 分区和文件系统还需要分别扩展。

`sda` 是 Linux 给**一块磁盘设备**起的名字。在你的虚拟机里，它指 VMware 提供给 Linux 的那块虚拟硬盘。

可以简单理解为下：

```
sda    整块虚拟硬盘，30 GB
├─sda1 第 1 个分区，挂载到 /boot
├─sda2 第 2 个分区，用作 swap（交换空间）
└─sda3 第 3 个分区，挂载到 /，也就是根分区
```

在 VMware 里把虚拟硬盘扩大后，Linux 看到了 `sda` 变成 30 GB，但第 3 个分区 `sda3` 仍然只有 11.4 GB。所以后面还需要把 `sda3` 扩大，再让里面的 XFS 文件系统使用新增空间。

使用 `parted` 确认空闲空间的位置：

```bash
parted -s /dev/sda unit GiB print free
```

输出显示 `sda3` 结束于约 13 GiB，后面紧跟约 17 GiB 的 `Free Space`。由于空闲空间连续位于根分区之后，才继续进行下一步。

### 安装 growpart 并处理中文环境报错

我的系统没有 `dnf`，使用 `yum` 安装：

```bash
yum install -y cloud-utils-growpart
```

直接执行 `growpart /dev/sda 3` 后出现：

```text
unexpected output in sfdisk --version [sfdisk，来自 util-linux 2.23.2]
```

这个版本的 `growpart` 无法识别中文环境下的 `sfdisk` 版本输出。通过 `LC_ALL=C` 让该命令使用英文环境，先模拟检查：

```bash
LC_ALL=C growpart -N /dev/sda 3
```

`-N` 是模拟运行。输出显示分区起始位置保持不变，末尾可以向后扩展。确认结果后正式执行：

```bash
LC_ALL=C growpart /dev/sda 3
```

输出包含 `CHANGED`，表明分区扩展成功。随后扩展挂载在 `/` 的 XFS 文件系统：

```bash
xfs_growfs /
df -h /
```

`xfs_growfs` 显示 data blocks 从 `2989824` 增加到 `7446267`。`df -h /` 显示根分区约 29 GB，其中约 18 GB 可用。

这里其实有一个问题：growpart的原理是什么呢？

`growpart` 常规用法是将分区扩展到后面连续空闲空间的末尾，或下一个分区之前，**没有通过普通位置参数直接指定“增加多少 GB”**。可以考虑支持设置结束位置的分区工具，例如 `parted` 的 `resizepart`。值得注意的是，上面提到了将分区扩展到后面连续空闲空间的末尾，我们前面使用`parted` 查看磁盘上各分区和未分配空间的**先后位置**，就能判断是不是连续的。这里sda3后面跟着一大堆空闲区域，那如果我想要扩展sda1之类的呢？这又是很多问题，这里并不介绍（实则笔者也不会）

需要注意，扩分区失败时不能把后续 `xfs_growfs` 的普通输出当成扩容成功。我第一次 `growpart` 报错后执行过 `xfs_growfs`，但 `df` 仍是 12 GB。最终应同时检查命令是否成功和文件系统容量是否增加。

## 再次导入与后续启动

磁盘扩容完成后，重新导入原来的文件：

```bash
docker load -i /root/canal-1.1.8.tar
```

这一次所有层完成加载，最后显示：

```text
Loaded image: canal/canal-server:v1.1.8
```

至此可以确认 Canal 镜像已导入。项目里的 Canal 服务设置了 `pull_policy: if_not_present`，后续 Compose 启动时可使用该本地镜像。

接下来在 Linux 虚拟机中进入项目目录，启动并查看状态：

```bash
docker compose -f dev/docker-compose.yml up -d
docker compose -f dev/docker-compose.yml ps -a
docker compose -f dev/docker-compose.yml logs --tail=100 java
```

首次启动还可能需要下载 Maven 依赖、初始化数据库并创建消息主题。`mq-init`、`kafka-init` 和数据卷初始化容器成功完成后显示 `Exited (0)` 是正常的。Java 启动后可以在虚拟机中测试：

```bash
curl -i http://127.0.0.1:8081/actuator/health
curl -i http://127.0.0.1:8080/api/shop-type/list
```

### 先确认命令的执行目录

导入镜像后，我最初在 `/root` 目录执行了启动命令，结果报错：

```text
stat /root/dev/docker-compose.yml: no such file or directory
```

`-f dev/docker-compose.yml` 是相对于当前目录查找配置文件的。我当时的项目位于 `/root/hm-dianping`，进入项目目录后重新执行即可：

```bash
cd /root/hm-dianping
docker compose -f dev/docker-compose.yml up -d
```

项目放在其他位置时，应改为实际路径。启动过程中，Compose 创建了网络、数据卷和容器，并等待 MySQL、Kafka、RocketMQ 等服务通过健康检查。第一次启动需要给数据库初始化和消息主题创建留出时间。

### 区分容器启动与应用就绪

执行 `docker compose -f dev/docker-compose.yml ps -a` 后，MySQL、Redis、Kafka、RocketMQ 显示 `healthy`，消息主题初始化容器显示 `Exited (0)`。Java 容器显示 `Up`，但起初日志还在下载 Maven 依赖，访问 8081 接口时连接被重置。

容器显示 `Up` 表示容器进程在运行，Spring Boot 是否已经准备好，还需要结合日志和接口判断。稍等片刻后再次检查：

```bash
docker compose -f dev/docker-compose.yml logs --tail=80 java
curl -i http://127.0.0.1:8081/actuator/health
```

健康接口随后返回了 **HTTP 200**，说明当时后端已经能够响应。此时 Nginx 的 `web` 容器却显示 `Exited (1)`，访问 8080 仍然失败，需要单独检查它的日志。

## 问题四：Nginx 写入 PID 文件失败

查看 web 日志：

```bash
docker compose -f dev/docker-compose.yml logs --tail=100 web
```

日志中真正导致退出的是下面这条：

```text
nginx: [crit] pwrite() "/run/nginx.pid" failed (1: Operation not permitted)
```

同一份日志还显示，当前镜像运行的是 `nginx/1.31.11`，虚拟机内核为 `Linux 3.10.0-1160.el7.x86_64`。日志前面的 `default.conf` 只读提示发生后，Nginx 已继续进入启动流程，不能仅凭这条提示判断它导致了退出。

再检查容器是否因内存不足被系统终止：

```bash
docker inspect --format '{{.Name}} exit={{.State.ExitCode}} oom={{.State.OOMKilled}}' \
  hm-dianping-java-1 hm-dianping-web-1
free -h
```

当时 Java 显示 `oom=false`，web 也显示 `oom=false`，但 web 的退出码为 1。虚拟机总内存只有约 2.8 GB，1.3 GB 的 swap 已使用约 1.2 GB，系统仍然有较大的内存压力。`oom=false` 只说明这两个容器当时没有被记录为 OOM 终止。

### 固定 Nginx 镜像版本

查询后发现，<span style="color:#e64340">旧版容器运行时或内核环境中出现过相同的 PID 文件写入错误，社区有使用较早 Nginx Alpine 镜像的处理案例</span>。这个线索不能单独证明我机器上具体是哪一层产生了错误，但值得作为兼容性尝试。[Nginx Docker 镜像相关问题](https://github.com/nginx/docker-nginx/issues/1059)

项目原来在 `dev/docker-compose.yml` 中使用 `nginx:alpine`。这个标签会随镜像更新指向不同版本。本次尝试将 `web` 服务的镜像固定为 `nginx:1.31.2-alpine`：

```yaml
  web:
    image: nginx:1.31.2-alpine
```

如果 Linux 虚拟机能够访问镜像仓库，可先拉取：

```bash
docker pull --platform linux/amd64 nginx:1.31.2-alpine
```

如果拉取再次超时，可以按照前面导入 Canal 的方式，在能访问仓库的 Windows Docker Desktop 中拉取、导出、传输，再在虚拟机中导入：

```powershell
docker pull --platform linux/amd64 nginx:1.31.2-alpine
docker save -o nginx-1.31.2-alpine.tar nginx:1.31.2-alpine
scp .\nginx-1.31.2-alpine.tar root@192.168.100.135:/root/
```

```bash
docker load -i /root/nginx-1.31.2-alpine.tar
```

准备好镜像并修改 Compose 后，只重新创建 web 服务：

```bash
docker compose -f dev/docker-compose.yml up -d --no-deps web
docker compose -f dev/docker-compose.yml ps -a
docker compose -f dev/docker-compose.yml logs --tail=50 web
```

### 在虚拟机内部验证

更换镜像后，我在 Linux 虚拟机内分别测试首页和代理接口：

```bash
curl -I http://127.0.0.1:8080/
curl -i http://127.0.0.1:8080/api/shop-type/list
```

首页返回 `HTTP/1.1 200 OK`，响应头显示 `Server: nginx/1.31.2`。分类接口同样返回 HTTP 200，JSON 中 `success` 为 `true`，并包含美食、KTV 等分类数据。这证明当时虚拟机内部的 Nginx 静态页面和 Nginx → Java → 分类接口链路已经跑通。

这次验证没有覆盖 Windows 浏览器访问、图片、登录或其他业务功能。固定旧版本镜像是当前环境中的兼容处理，长期使用还需要评估旧系统、容器运行时和镜像的升级。虚拟机内存与 swap 的使用情况也值得继续观察。

## 问题五：RocketMQ 容器运行中，但健康检查失败

项目跑通后，我重新拉取 Canal 镜像，再次启动项目时遇到了一个新错误：

```text
dependency failed to start: container hm-dianping-rocketmq-1 is unhealthy
```

检查容器状态后，RocketMQ 显示 `Up (unhealthy)`。这说明容器仍在运行，但 Docker 健康检查没有通过。由于其他服务依赖 RocketMQ 的健康状态，Compose 没能完成这次启动。

### 先检查并释放内存

虚拟机最多只能分配约 3 GB 内存，此前 `free -h` 显示 swap 已经用了大部分。查看 `docker ps -a` 后，我发现还有其他项目的 Nacos 和 Redis 正在运行。确认当前没有使用它们后，停止这两个独立容器：

```bash
docker stop nacos redis
```

点评项目使用的是 `hm-dianping-redis-1`。这里停止的是另外两个容器，停止容器不会删除容器和数据，以后需要时可以用 `docker start nacos redis` 启动。

停止无关服务后，RocketMQ 仍然显示 `unhealthy`。因此接着查看日志和健康检查记录：

```bash
docker compose -f dev/docker-compose.yml logs --tail=100 rocketmq
docker inspect --format '{{json .State.Health}}' hm-dianping-rocketmq-1
free -h
```

### 找出是哪一步内存不足

容器日志显示 Broker 曾经启动成功：

```text
The broker[hmdp-broker, rocketmq:10911] boot success
```

健康检查记录中则出现了：

```text
os::commit_memory(...) failed; error='Cannot allocate memory' (errno=12)
Health check exceeded timeout (8s)
```

项目的健康检查会运行 `mqadmin clusterList` 查询 Broker。`mqadmin` 每次运行都要另外启动一个 Java 进程。RocketMQ 5.3.2 的管理工具脚本默认设置了 `-Xms1g -Xmx1g`。在这台内存紧张的虚拟机中，健康检查进程出现了内存分配失败和超时。[RocketMQ 5.3.2 管理工具脚本](https://raw.githubusercontent.com/apache/rocketmq/rocketmq-all-5.3.2/distribution/bin/tools.sh)

Broker 进程处于运行状态，并不代表额外启动的健康检查进程也能成功执行。这次日志明确记录了健康检查内存分配失败，但不能仅凭它断定其他时间的超时也都是同一个原因。

### 测试降低管理命令的内存

我先只给这一次 `mqadmin` 命令设置较小的 JVM 内存：

```bash
docker compose -f dev/docker-compose.yml exec \
  -e _JAVA_OPTIONS="-Xms64m -Xmx128m -Xmn32m" \
  rocketmq sh mqadmin clusterList -n mq-nameserver:9876
```

输出中成功查到了 `HmdpCluster` 下的 `hmdp-broker`，地址为 `rocketmq:10911`。这说明当时 Broker 可以通过 NameServer 查询到，而且管理命令使用较小的 JVM 配置后能够运行。

### 修改健康检查和初始化任务

确认测试成功后，我编辑 `dev/docker-compose.yml`，将 `rocketmq` 服务的健康检查改为：

```yaml
    healthcheck:
      test: [CMD-SHELL, '_JAVA_OPTIONS="-Xms64m -Xmx128m -Xmn32m" sh mqadmin clusterList -n mq-nameserver:9876 | grep -q hmdp-broker']
      interval: 10s
      timeout: 8s
      retries: 30
```

这里的 `_JAVA_OPTIONS` 只作用于健康检查启动的 Java 进程，不修改 Broker 自身的 JVM 内存配置。`mq-init` 服务也会用 `mqadmin` 创建主题，因此我在它原有的 `environment` 中增加相同的设置：

```yaml
  mq-init:
    environment:
      JAVA_OPT_EXT: '-Xms64m -Xmx128m'
      _JAVA_OPTIONS: '-Xms64m -Xmx128m -Xmn32m'
```

这里只展示需要关注的部分，原来的 `image`、`command`、`volumes` 和 `depends_on` 等配置都要保留。修改后检查 Compose 配置，再启动项目：

```bash
docker compose -f dev/docker-compose.yml config --quiet
docker compose -f dev/docker-compose.yml up -d
docker compose -f dev/docker-compose.yml ps -a
```

这次调整后项目成功启动。检查时应关注 RocketMQ 是否显示 `healthy`，以及 `mq-init` 是否成功完成并显示 `Exited (0)`。如果仍有问题，可以重新查看健康检查记录。3 GB 内存运行完整中间件环境仍然比较紧张，这组参数也不保证适合其他机器。

## 浏览器访问时还要检查端口绑定

项目的开发 Compose 配置中，`web` 默认只绑定虚拟机本机地址：

```yaml
ports:
  - '127.0.0.1:${HMDP_WEB_PORT:-8080}:80'
```

这意味着虚拟机本身可以通过 `127.0.0.1:8080` 测试。若要让 Windows 浏览器通过虚拟机 IP 访问，需要结合网络安全需求，将 `web` 的端口映射改为：

```yaml
ports:
  - '${HMDP_WEB_PORT:-8080}:80'
```

修改后在项目目录执行：

```bash
docker compose -f dev/docker-compose.yml up -d web
docker compose -f dev/docker-compose.yml ps
```

再从 Windows 访问 `http://192.168.100.135:8080/`。开放绑定后，能够到达虚拟机该端口的其他设备也可能访问页面，因此还要结合 VMware 网络模式和实际防火墙规则控制访问范围。

排查访问失败时，可以先区分三个阶段。镜像拉取失败时检查 Registry 网络和 DNS。容器创建后检查服务状态、日志与资源。虚拟机内部接口正常而 Windows 无法访问时，再检查端口绑定、虚拟网络和防火墙。
