<p align="center">
  <img src="https://podbuddyapp.com/assets/img/app-icon-1024-20261220.png" width="112" alt="PodBuddy">
</p>

<h1 align="center">PodBuddy</h1>

<p align="center">
  <strong>macOS 上的 iPod Classic 音乐管理器，无需 iTunes。</strong><br>
  本地曲库、播放、播客、有声书和 iPod 管理，一个应用。
</p>

<p align="center">
  <a href="https://podbuddyapp.com/">官网</a> ·
  <a href="https://podbuddyapp.com/guides/">使用指南</a> ·
  <a href="../../releases/latest">下载</a> ·
  <a href="https://podbuddyapp.com/about/">关于</a> ·
  <a href="README.md">English</a>
</p>

<p align="center">
  <img src="https://podbuddyapp.com/assets/shots/music-light-20261220.png" width="820" alt="PodBuddy 的 iPod 音乐管理页">
</p>

> **这是产品与发布仓库。** PodBuddy 是专有软件，源码不在这里公开。此仓库只包含
> 产品页、许可文档和发布包。

## 下载

在 [Releases](../../releases/latest) 下载最新的 macOS 版本。每个版本都列出
版本号、系统要求、校验值和用户可见的更新内容。如果下载地址无法打开，请查看
[官网](https://podbuddyapp.com/)。

## 系统要求

- macOS 13 或更高版本
- iPod Classic 第 6 代或第 7 代

其它 iPod 机型没有在真机上验证，不在支持范围内。当前构建是 ad-hoc 签名，尚未
公证。第一次打开时的处理方法见[安装说明](https://podbuddyapp.com/guides/ipod-classic-mac-sync/)。

## 能做什么

- 本地音乐库：封面网格、列表或 Cover Flow；搜索、排序、筛选和多选
- 本地与 iPod 曲目都能编辑标签；按需匹配歌词
- 音乐、播客和有声书的播放条与顶栏迷你播放器；有声书支持章节查看与跳转
- 本地音乐导入，导入前检查重复项
- 格式转换：mp3、m4a、aiff、wav 原样复制；FLAC 等无损源转成 16 位 ALAC，
  采样率最高 48 kHz；OGG、Opus 等有损源转成 AAC 256 kbps。原文件不会被改动。
- 可选的标签和内嵌封面补全；不覆盖文件里已有的标签
- 设备曲库与播放列表管理：新建、改名、删除、加歌、移出
- 播客、有声书、视频和照片
- 回收站：删除的 iPod 文件保留 7 天
- 备份与还原：默认包含设备信息、iTunesDB、播放列表和封面，音乐文件可选
- 曲库修复：清理没有索引记录的文件、断开失效记录，并重新校验数据库

## 重要边界

- PodBuddy 不绕过账号权益、付费墙或受保护的音频。
- 曲库修复不是数据恢复，也不修复硬件损坏。
- 请只用于你合法拥有的音乐。
- 改变设备曲库之前先备份。默认备份不含音乐文件。

## 使用指南

- [在 Mac 上把音乐放进 iPod Classic](https://podbuddyapp.com/guides/ipod-classic-mac-sync/)
- [iPod Classic 支持哪些格式？FLAC 要怎么转](https://podbuddyapp.com/guides/ipod-classic-flac-formats/)
- [专辑封面不显示，怎么修](https://podbuddyapp.com/guides/ipod-classic-artwork/)
- [曲库损坏、歌曲消失，怎么修](https://podbuddyapp.com/guides/ipod-classic-repair/)
- [备份与还原](https://podbuddyapp.com/guides/ipod-classic-backup/)
- [iPod Classic 音乐管理软件怎么选](https://podbuddyapp.com/guides/ipod-classic-alternatives/)

## 反馈

可复现的问题、兼容性报告和功能请求请走 [Issues](../../issues/new/choose)。
不要上传个人音乐、账号凭据或其他敏感数据。涉及设备问题时，请附上 iPod 型号、
macOS 版本、PodBuddy 版本、操作步骤和屏幕上的提示。

## 许可

PodBuddy 是专有软件。见 [LICENSE](LICENSE) 和
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。1.0.0–1.4.0 按 MIT 许可发布；
当前许可从 1.5.0 起适用。

与 Apple 无关。iPod 是 Apple Inc. 的商标。
