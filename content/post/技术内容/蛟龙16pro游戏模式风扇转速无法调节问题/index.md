---
title: "蛟龙16pro游戏模式风扇转速无法调节问题"
description: 解决蛟龙16pro风扇卡在2700，按动+无法调节的问题
date: 2026-12-13T13:35:55+08:00
image: 1.webp
math: 
license: 
categories:
    - 技术相关
comments: true
draft: flase
build:
    list: always    # Change to "never" to hide the page from the list
---

## 前言

在之前，我就遇到过多次因蛟龙16pro驱动问题而无法调节游戏模式的转速问题。具体问题表现在

![](2.webp)

该图最大转速为2700，鼠标移动在“+”或“-”能够显示高亮，但是按下却没有反应。办公模式和狂飙模式没有问题。需要注意的是，这里卡住的是界面中的**最大转速设置值**。风扇的实际转速有时仍会超过 2700 RPM，因此不能认为风扇本身被固定在了 2700 RPM。

所以给这个问题定性的话就是：驱动控制转速的控制逻辑有问题。

之前在网络上查找这部分的原因，发现并没有太多相关的内容，后来使用直接删除驱动并重新下载的方法解决了这一问题。但是这样做实在是太麻烦，于是我就想找到造成这一问题的根本原因是什么。

经过检查控制中心的配置文件和程序逻辑后，发现这个问题可以通过修改一项配置解决，而不需要每次都重新安装控制中心。

## 排查过程

### 查看日志

在该文件的目录中有个ErrorLog的文件夹，记录了各时间和各时间段的日志，打开今天的日志，发现其记录了各种信息，比如Cpu、Gpu转速

<img src="3.webp" title="" alt="" width="375" />

可以看到相关的日志内容如上

继续搜索日志中的 `Set_FanSpeed`、`Set_MaxFanSpeedSlider` 和 `SetSP_PerformaceMode`，发现切换到游戏模式对应的 `BalanceMode` 时，程序记录了：

```text
Set_FanSpeed
Value: 27

Set_MaxFanSpeedSlider
Setting MaxFanSpeedSlider to :0

SetSP_PerformaceMode
BalanceMode
```

这里的 `27` 对应界面上的 **2700 RPM**。程序在进入游戏模式时读取并使用了这个值，同时将滑条位置设为 0。

其他模式下，日志中还能看到通过按钮调整数值的记录，例如：

```text
SetSP_MaxFanSpeedButton
ON

Set_FanSpeed
Value: 51
```

这与实际现象一致：办公模式和狂飙模式可以调节，游戏模式却加载了异常的 `27`。

### 保存的配置 

继续查看安装目录，发现了一个名为 `AppMachineInfo` （使用base64编码）的文件，在该文件可以看到其中包含控制中心版本、各模式保存的风扇数值以及其他设置。

结合程序代码确认，各模式的风扇配置分别保存在不同的行。出现问题时，游戏模式对应的保存值是：

```text
27
```

也就是界面上的 **2700 RPM**。

这解释了为什么切换到游戏模式时，程序会反复加载 `27`：它读取到的游戏模式配置本身就是这个值。

### 查看加减号的逻辑

这时候一切看起来都还好，除了游戏模式对应的保存值是2700RPM。因为我明确知道，它对应的最小值应该是3500.

接下来查看控制中心的程序逻辑，发现我使用的 **0.3.14 版本**为不同模式设置了不同的允许范围：

| 模式     | 最大转速设置范围 |
| -------- |:---------------- |
| 狂飙模式 | 5000～5800 RPM   |
| 游戏模式 | 3500～5000 RPM   |
| 办公模式 | 2200～3500 RPM   |

这里的范围指的是**界面上“最大转速”设置项的可选范围**，不是风扇实际转速必须始终处于这个范围。

每次点击 `+` 或 `-`，程序会先计算新数值，再检查新数值是否处于当前模式的允许范围内。如果不在范围内，就直接放弃修改。

游戏模式出现异常时，计算过程相当于：

```text
当前保存值：2700 RPM
点击一次 +：尝试设置为 2800 RPM
```

由于 2800 RPM 仍然低于游戏模式的最低可选值 3500 RPM，程序拒绝了这次修改。之后再次点击 +，程序还是从 2700 开始计算，因此数值永远无法通过按钮逐步回到合法范围。

到这里，问题就比较清楚了：**配置文件中保存了一个低于游戏模式允许范围的值，而按钮的范围检查没有提供从异常值恢复的途径。**

## 问题小总结

到目前位置，我大致已经比较清楚这一问题出现的原因了，由于未知因素，游戏模式的风扇转速最低值变为了2700，想要加减的时候会进行分支判断，但2700不在合理范围，所以就无法进行操作。

不过现在我还没有完全知道为什么风扇的最低转速会变成2700这一神奇的数字（之前遇到的好几次这种情况都是2700这个转速），但知道了问题的原因就有了解决的思路

## 解决方法

下面的命令会将游戏模式保存的最大转速恢复为 **3500 RPM**，并在桌面创建原配置文件的备份。

### 1. 完全退出控制中心

关闭控制中心窗口后，再检查任务栏右下角的系统托盘。如果控制中心仍在后台运行，请右键选择退出。

如果程序没有完全退出，它可能会用内存中的旧配置覆盖修改后的文件。

### 2. 以管理员身份打开 PowerShell

点击开始菜单，搜索 `PowerShell`，右键选择 **“以管理员身份运行”**。

配置文件位于 `Program Files` 目录下，普通权限无法修改。窗口标题中应包含“管理员”。

### 3. 执行修复命令

复制下面的**整行命令**，粘贴到管理员 PowerShell 中并回车：

```powershell
$p='C:\Program Files (x86)\蛟龙游戏控制中心\AppMachineInfo'; if(-not ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)){throw '请以管理员身份运行 PowerShell'}; if(Get-Process -Name '蛟龙游戏控制中心' -ErrorAction SilentlyContinue){throw '请先完全退出蛟龙游戏控制中心'}; $l=[IO.File]::ReadAllLines($p); if($l.Length -lt 9){throw '配置文件格式不符，已停止'}; $b=Join-Path ([Environment]::GetFolderPath('Desktop')) ('AppMachineInfo-backup-'+(Get-Date -Format 'yyyyMMdd-HHmmss')); Copy-Item -LiteralPath $p -Destination $b -ErrorAction Stop; $a=[IO.File]::GetAttributes($p); try{[IO.File]::SetAttributes($p,($a -band (-bnot [IO.FileAttributes]::ReadOnly))); $l[2]='MzU='; [IO.File]::WriteAllLines($p,$l)} finally{[IO.File]::SetAttributes($p,$a)}; Write-Host "修复完成，备份：$b"
```

这里之所以不使用多行命令是因为powershell的复制粘贴多行命令行可能会出现错位的情况

命令中的 `MzU=` 是数字 `35` 的 Base64 编码（前面也提到了这个文件是base64编码的，所以直接打开文件并不能阅读，当然有多种方式查看Base64编码的文件），对应界面中的 **3500 RPM**。命令只修改游戏模式对应的配置行，并在操作前备份原文件。

如果提示“请先完全退出蛟龙游戏控制中心”，请再次检查系统托盘，退出程序后重新执行。

### 4. 验证结果

重新打开蛟龙游戏控制中心，切换到游戏模式：

1. 检查“最大转速”是否显示为 **3500 RPM**。
2. 点击 +，检查是否可以调整到 **3600 RPM**。
3. 切换到其他模式，再切回游戏模式，检查设置是否仍然正常。

如果能够正常调整，说明游戏模式保存的异常值已经修复。