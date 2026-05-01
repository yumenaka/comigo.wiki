# 更新日志（中文）

本页按版本整理 ComiGo 的历史更新。内容基于 GitHub Releases 中已填写的发布报告，并补齐为中文摘要。

## v1.2.29 发布准备 - Unreleased

- 版本号更新到 v1.2.29。
- 根目录默认入口改为无托盘版本，适合 CLI、Linux 服务与 Docker 场景。
- Docker 镜像改为构建 ./cmd/comi，避免容器内初始化系统托盘。
- 新增 make release-check 与 make release-commands，用于发布前检查和打印发版命令。

## [v1.2.28](https://github.com/yumenaka/comigo/releases/tag/v1.2.28) - 2026-04-27

- 新增 --base-path 参数，用于设置反向代理基础路径，例如 /some/path。
- 未设置时仍使用站点根路径。
- Docker Compose 示例展示了在子路径下部署 ComiGo 的方式。

## [v1.2.26](https://github.com/yumenaka/comigo/releases/tag/v1.2.26) - 2026-04-26

- 新增离线模式，可直接在浏览器中读取本地文件。
- 文件不需要上传到服务器，处理过程在浏览器端完成。
- 离线阅读器页面可下载为便携 HTML 文件，也可作为 PWA 使用。

## [v1.2.25](https://github.com/yumenaka/comigo/releases/tag/v1.2.25) - 2026-04-16

- 新增卷轴模式同步翻页。
- 优化设置页面。
- 升级方式：运行 comi -u。

## [v1.2.24](https://github.com/yumenaka/comigo/releases/tag/v1.2.24) - 2026-03-25

- 发布 Terminal User Interface 1.0。
- 提供更适合终端环境的交互入口。

## [v1.2.22](https://github.com/yumenaka/comigo/releases/tag/v1.2.22) - 2026-03-20

- 新增版本检查功能。
- 新增 TUI 界面。

## [v1.2.20](https://github.com/yumenaka/comigo/releases/tag/v1.2.20) - 2026-03-05

- 右侧设置栏新增书籍搜索框。
- 更容易在大型书库中定位书籍。

## [v1.2.19](https://github.com/yumenaka/comigo/releases/tag/v1.2.19) - 2026-02-25

- 支持自定义主题。
- macOS 版本开始提供 DMG 包。

## [v1.2.18](https://github.com/yumenaka/comigo/releases/tag/v1.2.18) - 2026-02-14

- 优化网页主题。
- 调整为更合理的配色。

## [v1.2.17](https://github.com/yumenaka/comigo/releases/tag/v1.2.17) - 2026-02-08

- 新增远程书库支持，作为实验性功能提供。
- 支持 SFTP 与 SMB 远程目录。
- 示例包括 sftp://user:pass@host:22/path 和 smb://guest@host:445/path。

## [v1.2.16](https://github.com/yumenaka/comigo/releases/tag/v1.2.16) - 2026-02-01

- 修复 Windows 右键菜单添加新书库时的问题。
- 优化初始界面。

## [v1.2.15](https://github.com/yumenaka/comigo/releases/tag/v1.2.15) - 2026-01-27

- 优化服务器设置页面。
- 同类选项现在按分组折叠显示。

## [v1.2.13](https://github.com/yumenaka/comigo/releases/tag/v1.2.13) - 2026-01-24

- 新增手动添加书签功能。
- 新增阅读历史管理界面。
- 优化上传页面等交互。

## [v1.2.11](https://github.com/yumenaka/comigo/releases/tag/v1.2.11) - 2026-01-23

- 优化阅读历史界面。
- 新增 EPUB 转换功能。
- 新增 ZIP 打包功能。

## [v1.2.10](https://github.com/yumenaka/comigo/releases/tag/v1.2.10) - 2026-01-22

- 新增网页实时日志显示功能。
- 修复若干小问题。

## [v1.2.9](https://github.com/yumenaka/comigo/releases/tag/v1.2.9) - 2026-01-20

- 新增网页播放器。
- 支持在线播放音频与视频。

## [v1.2.8](https://github.com/yumenaka/comigo/releases/tag/v1.2.8) - 2026-01-19

- 修复 Windows 图标。
- 修复 Windows 书库管理相关问题。

## [v1.2.6](https://github.com/yumenaka/comigo/releases/tag/v1.2.6) - 2026-01-14

- 支持通过环境变量配置。
- 新增 Docker 镜像。
- 新增 Debian 包。

## [v1.2.4](https://github.com/yumenaka/comigo/releases/tag/v1.2.4) - 2026-01-12

- 新增手动扫描书库。
- 显示书籍数量。
- 改善翻页界面。

## [v1.2.3](https://github.com/yumenaka/comigo/releases/tag/v1.2.3) - 2026-01-04

- 新增插件系统。
- 内置自动翻页、自动滚动与时钟插件。

## [v1.2.2](https://github.com/yumenaka/comigo/releases/tag/v1.2.2) - 2026-01-01

- 缓存封面图片，改善大量文件场景下的体验。
- 修复视频文件扫描 Bug。
- 改进一键安装脚本，并提供中国大陆加速参数。

## [v1.1.9](https://github.com/yumenaka/comigo/releases/tag/v1.1.9) - 2025-12-28

- 新增阅读历史记录，方便继续上次阅读。
- 新增定期自动扫描书库，自动发现新书与变更。
- 统一界面风格，并修复安装脚本相关问题。

## [v1.1.7](https://github.com/yumenaka/comigo/releases/tag/v1.1.7) - 2025-12-15

- 跳过已扫描文件，加快批量扫描。
- 修复删除书库时未清理对应书籍数据的问题。

## [v1.1.6](https://github.com/yumenaka/comigo/releases/tag/v1.1.6) - 2025-12-08

- 新增托盘程序支持，Windows 为 comigo.exe，macOS 为 Comigo.app。
- Windows 托盘功能支持注册与清理右键菜单。
- 网页翻页模式支持鼠标滚轮翻页。

## [v1.1.4](https://github.com/yumenaka/comigo/releases/tag/v1.1.4) - 2025-11-12

- 自动保存与恢复阅读进度。
- 内置 Tailscale 远程连接，方便跨设备访问。
- 支持多个书库分批展示，并改进标签页同步、隐藏文件处理和慢网加载体验。

## [v1.0.3](https://github.com/yumenaka/comigo/releases/tag/v1.0.3) - 2025-05-06

- 重写翻页阅读模式，新增滑动翻页与自动对齐。
- 全面优化设置面板，修改选项后立即生效。
- 卷轴模式新增快捷键、分页加载和实验性静态模式。
- 技术栈从 Vue 迁移到 HTMX + Alpine.js，并修复大量扫描相关问题。

## [v0.9.13](https://github.com/yumenaka/comigo/releases/tag/v0.9.13) - 2024-12-03

- 修复扫描非 UTF-8 Zip 文件时程序崩溃的问题。

## [v0.9.12](https://github.com/yumenaka/comigo/releases/tag/v0.9.12) - 2024-12-01

- 删除文件时同步删除对应书籍。
- 重做上传功能，文件上传到第一个可用书库。
- 修复网页切边功能和页码显示等 Bug。

## [v0.9.11.1](https://github.com/yumenaka/comigo/releases/tag/v0.9.11.1) - 2024-08-25

- 修复 issue #40。
- 修复 EPUB 总页数识别问题。

## [v0.9.10](https://github.com/yumenaka/comigo/releases/tag/v0.9.10) - 2024-08-18

- Comitia 版本。
- 发布面向活动展示的介绍与下载信息。

## [v0.9.9_fix](https://github.com/yumenaka/comigo/releases/tag/v0.9.9_fix) - 2024-08-12

- 修复书架中书籍显示不全的问题。

## [v0.9.8beta2](https://github.com/yumenaka/comigo/releases/tag/v0.9.8beta2) - 2024-03-02

- 修复文件上传后未重新扫描上传文件夹的问题。

## [v0.9.8beta1](https://github.com/yumenaka/comigo/releases/tag/v0.9.8beta1) - 2024-02-24

- 支持纯图片 PDF 文件。
- 卷轴模式支持无限滚动或分页加载。

## [v0.9.7-1](https://github.com/yumenaka/comigo/releases/tag/v0.9.7-1) - 2024-01-10

- 修复返回书架最上层时需要额外多点一次按钮的问题。

## [v0.9.7](https://github.com/yumenaka/comigo/releases/tag/v0.9.7) - 2023-12-29

- 新增快速切换下一话，可在阅读界面顶部或底部切换章节。
- 完善服务器设置，配置文件可保存到服务器。
- 优化界面与图标，并补充按钮提示的英文、日文翻译。
- 修复 EPUB 排序、返回上一页、comi --config 和设置页添加路径扫描崩溃等问题。

## [v0.9.5](https://github.com/yumenaka/comigo/releases/tag/v0.9.5) - 2023-09-15

- 网页端可添加书库并修改服务器配置。
- 修复若干 Bug。
- 更改跨页匹配，并在返回书架时记住滚动位置。

## [v0.9.4](https://github.com/yumenaka/comigo/releases/tag/v0.9.4) - 2023-07-20

- 完善配置热重载。
- 修复登录页面 Bug。

## [v0.9.3](https://github.com/yumenaka/comigo/releases/tag/v0.9.3) - 2023-07-18

- 修复书架排序 Bug。

## [v0.9.2.1](https://github.com/yumenaka/comigo/releases/tag/v0.9.2.1) - 2023-06-26

- 新增书架显示模式。
- 修复若干 Bug。

## [v0.9.1](https://github.com/yumenaka/comigo/releases/tag/v0.9.1) - 2023-06-17

- 修复日语环境错误。
- 用户密码登录改为 JWT 实现。
- 包含 issue #25 的 Bug 修复测试内容，部分新功能仍未完全实现。

## [v0.9.0](https://github.com/yumenaka/comigo/releases/tag/v0.9.0) - 2022-12-13

- 默认读取 EPUB 的 OPF 设置并重新排序图片。
- 卷轴模式支持自定义页边距。
- 修复若干 Bug。

## [v0.8.9](https://github.com/yumenaka/comigo/releases/tag/v0.8.9) - 2022-07-24

- 新增跨设备同步，可把手机当遥控器。
- 新增文件上传。
- 新增 Windows 系统右键菜单。
- 优化卷轴模式、服务器状态查看和右上角快捷图标。
- 简化书名显示，并修复 Linux 平台问题。

## [v0.8.2](https://github.com/yumenaka/comigo/releases/tag/v0.8.2) - 2022-06-16

- 设置界面新增切换全屏按钮。
- 修复若干 Bug。

## [v0.8.1](https://github.com/yumenaka/comigo/releases/tag/v0.8.1) - 2022-06-15

- 新增书籍与书架重新排序，可按文件名、修改时间、文件大小正序或倒序排序。
- 可使用 SQLite 数据库保存扫描数据，避免重复扫描。
- 支持 PDF 与 MP4 等文件，当前以浏览器打开为主。

## [v0.7.3](https://github.com/yumenaka/comigo/releases/tag/v0.7.3) - 2022-04-09

- Web UI 新增二维码，并将设置区域改为正方形。
- 支持 GIF。
- 修复开启 Web 缓存时切边与黑白化出错的问题。

## [v0.7.2](https://github.com/yumenaka/comigo/releases/tag/v0.7.2) - 2022-04-04

- 新增已读取图片缓存。
- 修复扫描和展示大量文件时崩溃的问题。

## [v0.7.1](https://github.com/yumenaka/comigo/releases/tag/v0.7.1) - 2022-03-30

- 优化阅读逻辑，省略解压过程。
- 新增书架，可在线阅读多本书。
- 新增自动切边、黑白模式、背景色设置等功能。
- 新增 Windows ARM64 编译版本，并修复部分 Bug。

## [v0.6.0](https://github.com/yumenaka/comigo/releases/tag/v0.6.0) - 2021-12-25

- 升级到 Vue 3.0。
- 界面更好看，也更易用。

## [v0.5.0](https://github.com/yumenaka/comigo/releases/tag/v0.5.0) - 2021-12-09

- 修复 Bug。
- 支持更多系统。

## [v0.4.5](https://github.com/yumenaka/comigo/releases/tag/v0.4.5) - 2021-12-06

- 新增女仆图标。
- 支持 .cbr 与 .cbz 文件。
- 可指定 Zip 文件编码和图片临时解压目录。

## [v0.4.4](https://github.com/yumenaka/comigo/releases/tag/v0.4.4) - 2021-04-07

- 修改临时文件缓存相关设置。

## [v0.4.3](https://github.com/yumenaka/comigo/releases/tag/v0.4.3) - 2021-02-17

- 网页端可选择阅读模板。

## [v0.4.2](https://github.com/yumenaka/comigo/releases/tag/v0.4.2) - 2021-02-07

- 修复部分命令行相关问题。

## [v0.4.1](https://github.com/yumenaka/comigo/releases/tag/v0.4.1) - 2021-01-27

- 新增国际化，支持中文、日文和英文。
- 新增卷轴、双页、单页、速写等 Web 阅读模板。
- 限制线程占用数并修复若干 Bug。

## [v0.3.0](https://github.com/yumenaka/comigo/releases/tag/v0.3.0) - 2021-01-14

- 优化命令行显示并修复 Bug。
- 初步实现多语言。
- Go 升级到 1.16 beta。

## [v0.2.3](https://github.com/yumenaka/comigo/releases/tag/v0.2.3) - 2020-10-23

- 默认在服务器端分析图片分辨率。

## [v0.2.2](https://github.com/yumenaka/comigo/releases/tag/v0.2.2) - 2020-09-02

- 在网页端分析图片分辨率并优化启动速度。
- 优化图片分析速度。
- 支持自定义阅读链接域名。

## [v0.2.1](https://github.com/yumenaka/comigo/releases/tag/v0.2.1) - 2020-08-16

- 维护版本。

## [v0.2.0](https://github.com/yumenaka/comigo/releases/tag/v0.2.0) - 2020-08-15

- 首次发布。
