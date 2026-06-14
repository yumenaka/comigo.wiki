# 02 功能介绍

ComiGo 的功能可以分成六类：格式支持、阅读模式、跨设备阅读、书库管理、桌面集成和部署能力。

## 支持的文件

ComiGo 可以读取本地文件夹，也可以读取常见压缩包和部分媒体文件。

| 类型 | 常见扩展名 |
| --- | --- |
| 图片 | `jpg`, `jpeg`, `png`, `gif`, `webp`, `bmp`, `tiff`, `heic`, `avif` |
| 压缩包 | `zip`, `cbz`, `rar`, `cbr`, `7z`, `tar`, `gz`, `bz2`, `xz` |
| 电子书与文档 | `epub`, `pdf` |
| 媒体 | `mp4`, `webm`, `mp3`, `wav`, `flac`, `ogg` |
| 网页 | `html`, `htm` |

实际可用格式会受运行平台和构建版本影响。如果某个文件无法打开，先确认它是否损坏，再查看 [10 常见问题](10-FAQ)。

## 阅读模式

- 书架模式：浏览所有书库和书籍。
- 滚动模式：适合条漫、长图和手机阅读。
- 翻页模式：适合传统漫画、双页阅读和横屏设备。
- 播放器模式：用于视频、音频等媒体文件。
- 在线阅读器：在浏览器本地打开压缩包或 PDF，不需要把文件上传到服务器。

翻页模式支持触摸滑动、自动翻页等阅读方式；滚动模式也支持同步翻页，适合手机或条漫阅读。

![滚动模式同步翻页](https://www.yumenaka.net/wp-content/uploads/2026/04/scroll.gif)

## 跨设备阅读

ComiGo 启动后会显示访问地址和二维码。手机与电脑在同一局域网时，可以扫码打开同一个书库。

常用能力包括：

- 阅读历史记录。
- 书签。
- 同一浏览器多标签同步。
- 滚动模式同步翻页。
- 用手机继续阅读电脑上的书库。

![跨设备同步翻页](https://www.yumenaka.net/wp-content/uploads/2026/01/Comigo_sync_page.gif)

同步翻页适合把电脑、手机、平板同时作为阅读设备，也适合同一浏览器的多个标签页保持进度一致。

## 书库管理

ComiGo 会扫描目录并生成书籍列表。你可以配置：

- 扫描深度。
- 最少图片数量。
- 自动重新扫描间隔。
- 排除路径。
- 本地书库或远程书库。
- 上传入口。
- 只读模式。
- 缓存目录和退出时清理缓存。

Web 设置页面可以折叠分组，常用配置可以在浏览器中修改并保存。

![服务器设置页面](https://www.yumenaka.net/wp-content/uploads/2026/01/wp_editor_md_7e1dcbd09fb1a1d55b6318f2553fbb33.jpg)

## 桌面集成

桌面版主要面向不想长期打开命令行窗口的用户。

- Windows、Linux、macOS 都提供绿色单文件程序或打包版本。
- Windows 托盘版可以在后台运行，不占用一个命令行窗口。
- Windows 可注册右键菜单，右键文件或文件夹后用 ComiGo 打开。
- 内置升级命令可用于更新 CLI 版本。

Windows 11 中，文件可以通过“右键 -> 打开方式 -> ComiGo”打开；文件夹可以通过“右键 -> 显示更多选项 -> 使用 Comigo 打开”添加为书库。

需要注意：如果某个文件夹已经作为书库添加，它下面的子文件夹和文件不会再作为单独入口重复添加。

## 远程书库

除本地目录外，配置里也支持多种远程地址形式：

```text
smb://workgroup;user:password@server/share/folder/books
sftp://user:password@host/path
webdav://host/path
http://host/path
https://host/path
s3://endpoint/bucket/prefix
```

其中 `http(s)` 指向另一个 ComiGo 服务主页，例如 `https://comigo.xyz/` 或带 base path 的地址。

新手建议先用本地目录跑通，再尝试远程书库。

## 插件

ComiGo 有内置插件系统，可用于自动翻页、自动滚动、时钟、小工具或自定义 JS/CSS。默认发行版已经内置了一些插件，用户插件可以放在配置目录下的 `plugins/` 目录。

## 音视频播放

除了漫画和图片，ComiGo 也可以作为简单的网页播放器使用。能否播放取决于浏览器是否支持对应音视频编码。

![网页播放器](https://www.yumenaka.net/wp-content/uploads/2026/01/wp_editor_md_e74e0fc035ef1dc07400fdbb8a5ee022.jpg)
