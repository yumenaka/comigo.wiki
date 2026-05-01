# ComiGo Wiki

ComiGo 是一个面向漫画、图片集和压缩包的本地阅读器。它把你的文件夹、压缩包或远程书库扫描成网页书架，然后用浏览器在电脑、手机、平板或电视上阅读。

![ComiGo 早期演示](https://camo.githubusercontent.com/01251d7b4d5dc475255e23f9f17ae82edfb7e7ce77f0d04267a3b5981e74ce2f/68747470733a2f2f7777772e79756d656e616b612e6e65742f77702d636f6e74656e742f75706c6f6164732f323032302f30382f73616d706c652e676966)

这份 wiki 从新手视角编写：先帮你判断该用哪个版本，再说明安装、启动、配置、Docker 部署和常见问题。

## 从这里开始

| 你想做什么 | 推荐阅读 |
| --- | --- |
| 快速了解 ComiGo 是什么 | [01 简介](01-Introduction) |
| 看支持哪些格式和阅读方式 | [02 功能介绍](02-Features) |
| 不安装，直接试用在线阅读器 | [03 在线体验与 PWA](03-Try-it-Online) |
| 选择 Windows、macOS、Linux、Docker 或源码安装 | [04 选择版本与安装](04-Install) |
| 用命令行启动书库 | [05 CLI 模式](05-CLI) |
| 修改端口、语言、账号、缓存、书库路径 | [06 配置文件](06-Config) |
| 在 NAS、服务器或群晖上部署 | [07 Docker 部署](07-Docker) |
| 管理书库、阅读模式、历史和书签 | [08 阅读与书库管理](08-Reading-and-Library) |
| 手机访问、账号密码、反向代理、Tailscale | [09 远程访问与安全](09-Remote-and-Security) |
| 遇到打不开、乱码、反代路径、WASM 等问题 | [10 常见问题](10-FAQ) |
| 查看各版本更新内容 | [中文更新日志](11-Changelog-ZH) / [日本語更新履歴](12-Changelog-JA) / [English Changelog](13-Changelog-EN) |

## 最短使用路径

如果你只是想在当前文件夹启动一个本地漫画书架：

```bash
comi .
```

然后打开终端里显示的地址，通常是：

```text
http://127.0.0.1:1234
```

如果你想让同一局域网的手机访问：

```bash
comi --host 0.0.0.0 /path/to/books
```

如果你只想在线打开一个本地压缩包，不搭建书库：

```text
https://comigo.xyz/reader
```

## 延伸阅读

- 项目仓库：https://github.com/yumenaka/comigo
- 官网：https://comigo.xyz/
- 在线阅读器：https://comigo.xyz/reader
- Docker 镜像：https://hub.docker.com/r/yumenaka/comigo
