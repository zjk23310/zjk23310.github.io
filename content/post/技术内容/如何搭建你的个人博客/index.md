---
title: "如何搭建你的个人博客"
description: 
date: 2026-12-07T12:35:28+08:00
image: 
math: 
license: 
categories:
    - 技术相关
comments: true
draft: false
build:
    list: always    # Change to "never" to hide the page from the list
---

## 前言

搭建个人网站，我觉得这对于刚开始学习Web开发或者对编程感兴趣的人是一件都想要做的事。比如我在学习完SpringBoot、Redis之后就想要试一试能不能通过目前所学习的知识来构建自己的网站（确切来说应该是网页）。项目很简单，我需要做的只是搭建数据库环境，写一些Restful风格的接口，再生成一个简易的简短页面。这样我就实现了一个简易的个人博客。

项目地址可以查看：[zjk23310/zjk23310.github.io: 个人页面](https://github.com/zjk23310/zjk23310.github.io)

### 真正的问题

1. 虽然搭建的过程如此简单，但是我仍觉得很不满意，即使我成功实现了增删改查博客。但我仍然不知道我真正想要这个网站做什么。后面我开始实现登录注册，希望让朋友们光顾这一网站，后面又增加了权限控制，上架、下架博客等功能但我始终不明白网站的核心诉求在哪。是仅仅为了展示自己还是让更多人参与进来？于是在各种摇摆中我的数据库字段也一直在更换，当更改变成常事的时候，我似乎就不想要在继续做下去了。尽管使用SpringBoot能够自己书写后端接口来实现更加丰富的功能，但有时能够抓准诉求更重要。

2. 拥有AI的辅助，开发看起来变得十分简单，情况也确实如此。但真实的部署却成为了问题，我拥有一些项目部署的经历。在今年暑假（26年），有一门数据库的课，我们组做的是校园二手平台，尽管组员都很摆烂并且我们功能着实完成的不多，但我仍学习到了一些知识。再加上黑马程序员的分布式、docker教程之类的课，部署我其实是能够实现的，当然，如今时代借助AI也很容易实现这些。但问题的关键在于：我有没有必要购买服务器以及域名？这些每个月都是相应的开销。

   以上问题相互作用我最终并没有将项目继续做下去。

## 技术方案

### 使用Cloudflare

上面提到了我在服务器方面遇到的问题，在最简单情况下，我可以不购买域名，仅仅使用ip地址，但是这样显然并不对用户友好（虽然我明白网站的用户除了我的朋友也没有别人）。那么我可以直接将自己的电脑作为服务器呢？

有的同学可能会说：我的电脑不是有IP地址吗？我直接将自己的电脑暴露出去作为服务器不就能解决问题了吗？

这是很直接的想法，但是却没有考虑到**这个地址不一定能从互联网直接访问**。因为你电脑上的ip地址通常是局域网IP，在同一局域网设备可能可以通过该ip访问你（如果做过计算机网络实验，或许对ping这一指令还有所了解），但很明显我朋友和我的网络环境并不一样。

要外网能够访问，我们可以有一个公网ip：如果网络有可从外网访问的公网ip，运营商和路由器允许相应连接的话，就可以让SpringBoot监听局域网接口，让Windows防火墙允许网站使用的接口。在路由器上设置端口转发，路由器收到的网站请求转发到自己电脑的ip和端口。这样朋友就可以通过**公网ip:端口**访问。

显然上面的方案也很麻烦，于是我查找了有没有更加方便的工具：Cloudflare便能解决这一问题。

#### Cloudflare简介

我认为对于工具的轻度使用可以简易了解而非死磕底层，如果真正感兴趣或需要深刻理解，底层再学习也不迟。

那么这里简单介绍一下Cloudflare：它是一家提供网络服务的公司，它可以作为访问者和网站服务器之间的中间层，提供网站加速、安全防护和 DNS 解析等服务

对于个人博客我们主要使用的是**Cloudflare Tunnel**。它可以在电脑和 Cloudflare 之间建立一条连接，让朋友通过 Cloudflare 提供的网址访问运行在我电脑上的网站。这样通常不需要公网 IP，也不用在路由器上配置端口转发。

一个比较清晰的图如下所示。

```text
朋友 → Cloudflare 接待处 ⇄ 已建立的通道 ⇄ 电脑  
                                         └─ 博客程序
```

但此时仍有一个问题：从图中我们可以看到Coudflare只是帮忙传递朋友的请求，但是真正执行操作的还是我们电脑自己的程序，那么朋友想要操作时，我的电脑就必须处于开机且执行程序的状态。这并不符合我的期望，所以我并没有继续维护原有的博客项目。

## 借助GitHub

有时候了解新技术的途径很莫名奇妙，前些日子我在学习Python，并且听说Python爬虫相关的知识，于是我便询问AI有没有什么简单的Python项目，AI推荐了几个之后，我开始查看。我还挺喜欢视奸别人的，所以我查看了各个作者的主页，然后有个作者的主页中有博客的地址：[Dunder Doc](https://stummjr.github.io/)。我看到这一网站的地址十分特殊，后缀是.github.io，在11月份的时候我才第一次的了解到了 自己用户名这一特殊的仓库。怀着好奇心，我询问AI，这个网页是怎么实现的，`.github.io` 是不是特殊的仓库。果然跟我猜测的一样，这里面别有洞天：

### GitHub Pages

`.github.io` 是 GitHub Pages 提供的默认网址后缀。GitHub Pages 是 GitHub 提供的静态网站托管服务，我们可以将网站发布到 GitHub 上，再通过网址让其他人访问。

如果创建一个名为 `用户名.github.io` 的仓库，并正确配置 GitHub Pages，就可以通过下面的地址访问自己的个人网站：

```
https://用户名.github.io/
```

这正好解决了我之前遇到的问题：不需要购买服务器，也不需要让自己的电脑一直开机。如果暂时不追求自定义域名，使用 GitHub 提供的默认网址也不需要额外购买域名。

那么，是不是把之前写的 Spring Boot 项目上传上去就行了呢？答案是否定的，因为 GitHub Pages 托管的是**静态网站**

### 静态网站和动态网站

在我原来搭建的博客中，文章存放在数据库里。用户访问文章时，Spring Boot 程序需要接收请求、查询数据库，再把结果返回给用户。也就是说，访问过程中需要有一个运行中的后端程序。

而静态博客的思路不同：我们可以提前将文章生成 HTML、CSS 等网页文件，然后将这些文件发布到 GitHub Pages。用户访问时，GitHub Pages 直接将已经生成好的文件发送给浏览器。所以说用户访问的实际上都是我已经构筑好的静态页面，也就是一个有一个html页面。这样部署和维护都很简单，但有得必有失，由于GithubPages本身不能运行自己的程序，只能够展示静态页面，如此一来，博客网站的功能相较于自己维护是减少了的。但是我重新思考了一下博客网站的定位，如果大部分内容都是文章，并且没必要增添繁琐的功能，静态博客就已经能够满足我的需求。

### 技术栈选择

我们展示的是静态网页，但是如果每次写文章都要重新创建并写html文件则会费时费力，而非更注重内容。为了解决这一问题可以使用**静态网站生成器**。它会根据文章内容、网站配置和主题模板，帮我们生成最终的网页文件。

这类工具比较常见的有Hugo、Hexo、Jekyll等，最终我选择了Hugo，使用md文档、git来完成整个博客

#### Hugo

hugo是静态网站生成器，它会读取我编写的md文档结合主题和网站配置生成浏览器能够访问的页面。hugo支持本地启动预览服务，可以预览服务，确认无误再发布。

主题涉及到页面的布局和样式。通常会提供文章列表、文章详情、导航栏等页面，也可能支持分类、标签、代码高亮等功能。我们可以选择一个自己喜欢的主题，再根据主题文档修改网站名称、个人介绍和菜单等配置。

既然要结合主题，那么如何选取主题以及hugo是怎样知道我们选取的主题并生成对应的html文件的呢？

##### hugo如何选择主题

[Hugo Themes](https://themes.gohugo.io/)在该网站你可以看到各种主题，如果想要下载相关的主题，你可以进入对应的github页面下载压缩包，如果仓库是主题本身，你可以将里面的内容放到你的git仓库文件夹（如果没有git仓库文件夹你可以自己**创建仓库并在本地初始化仓库并与远程仓库关联**，或者**clone你的远程仓库替换掉除git以外的所有文件再push到远程仓库**，如果不理解git相关操作，可以询问AI，或者直接将该网页连接投喂给ai，agent自己动手操作。**AI always help**）。如果是模板的话处情况则不同。

如果你想保留多个theme，可以创建themes将主题文件存入，并在配置文件中指定选择的主题。

##### Hugo如何生成网页

当我们运行 Hugo 时，它会读取文章和网站配置，并根据页面类型选择合适的模板。例如，首页可以使用首页模板，文章页面则使用文章模板。接着，Hugo 将文章内容转换成 HTML，结合文章的标题、日期等信息填入模板，生成最终的网页。

#### Github Actions

我们知道hugo可以构建页面，那么这意味着书写完成文章并不代表着结束，还需要手动使用hugo构建页面才算完成，这样并不算完善（不过一般在书写完成之后我要构建自查一下，其实也没问题），那么就可以使用Github Actions

GitHub Actions 可以根据配置自动执行任务。在我的个人主页展示仓库中就使用到了这一技术。我使用Github Actions来构建贪吃蛇的svg图，这样就可以做到自动更新。如果你想要了解相关的内容可以查看：[zjk23310/zjk23310](https://github.com/zjk23310/zjk23310)这一仓库。

在这个仓库中，GithubActions则会自动运行hugo生成网站的html页面，再将生成的文件发布到GithubPages。

其实我们可以看到很多这种情况：一件繁琐而重复的事情都要被尝试能否自动化。人类的繁琐的体力劳动被机器人取代，人类简单的检索信息的劳动被浏览器取代，现在人类的脑力劳动是否是重复利用现有的知识呢？于是AI大行其道，从这个角度思考还挺有趣的。

## 动手搭建

介绍完基本原理，下面就来实际搭建一个博客。整个过程可以概括为：安装工具、创建网站、添加主题，最后发布到 GitHub Pages。

### 安装 Git 和 Hugo

首先安装 [Git](https://git-scm.com/install/) 和 [Hugo](https://gohugo.io/installation/)。Hugo 建议安装 **extended 版本**，这样能兼容更多主题。

安装完成后，打开 PowerShell，输入以下命令检查：

```
git --version
hugo version
```

如果都能看到版本号，说明安装成功。

### 创建 Hugo 网站

在想要存放博客的文件夹中打开 PowerShell，执行：

```
hugo new site my-blog
cd my-blog
git init
```

这样就创建了一个名为 `my-blog` 的 Hugo 网站，并将它初始化为 Git 仓库。

### 安装主题

这里以 [Ananke 主题](https://github.com/gohugo-ananke/ananke)为例。在 `my-blog` 文件夹中执行：

```
git submodule add https://github.com/gohugo-ananke/ananke themes/ananke
```

然后打开网站根目录下的 `hugo.toml`，修改为：

```
baseURL = 'https://你的GitHub用户名.github.io/'
languageCode = 'zh-cn'
title = '我的博客'
theme = 'ananke'
```

其中，`baseURL` 要替换成自己的 GitHub Pages 地址，`title` 可以改成自己喜欢的博客名称。

### 创建文章并本地预览

执行下面的命令创建文章：

```
hugo new content posts/my-first-post.md
```

打开生成的 `content/posts/my-first-post.md`，修改标题和正文。文章顶部通常有一个 `draft` 字段，将它设为 `false`，文章才会在正式构建时发布。

接着运行：

```
hugo server -D
```

在浏览器中打开终端显示的地址，通常是 `http://localhost:1313/`，就可以预览博客。预览结束后，在终端按 `Ctrl + C` 停止服务。

> `-D` 表示本地预览时也显示草稿；正式发布时，仍需要将文章的 `draft` 设为 `false`。

### 创建 GitHub 仓库

在 GitHub 上新建一个**公开仓库**，仓库名称填写：

```
你的GitHub用户名.github.io
```

为了方便上传已有的本地项目，创建时先不要勾选自动生成 README 等文件。

创建完成后，在仓库页面的 **Settings → Pages** 中，将 **Build and deployment** 下的 **Source** 设为 **GitHub Actions**。

### 配置自动部署

在博客根目录下创建文件：

```
.github/workflows/hugo.yml
```

将下面的内容写入该文件：

```
name: Deploy Hugo site

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}

    steps:
      - name: 下载仓库
        uses: actions/checkout@v4
        with:
          submodules: recursive

      - name: 安装 Hugo
        uses: peaceiris/actions-hugo@v3
        with:
          hugo-version: latest
          extended: true

      - name: 构建网站
        run: hugo --minify

      - name: 上传网站文件
        uses: actions/upload-pages-artifact@v3
        with:
          path: public

      - name: 发布到 GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

其中 `submodules: recursive` 用于下载我们通过 Git 子模块添加的主题；Hugo 构建完成后，生成的网站文件会被发布到 GitHub Pages。

### 上传并访问博客

回到 PowerShell，将本地网站推送到刚才创建的仓库。注意替换命令中的用户名：

```
git add .
git commit -m "创建个人博客"
git branch -M main
git remote add origin https://github.com/你的GitHub用户名/你的GitHub用户名.github.io.git
git push -u origin main
```

推送完成后，打开仓库的 **Actions** 页面，可以查看构建和部署的进度。等待工作流运行成功，再访问：

```
https://你的GitHub用户名.github.io/
```

如果能看到博客页面，就说明搭建成功了。

之后每次发布文章，只需要新建或修改 Markdown 文件，再执行：

```
git add .
git commit -m "更新文章"
git push
```

GitHub Actions 会自动重新构建和发布网站。具体配置也可以参考 [Hugo 快速入门](https://gohugo.io/getting-started/quick-start/) 和 [GitHub Pages 工作流文档](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)。