# 04 选择版本与安装

安装前先判断自己的使用场景。

| 场景 | 推荐版本 |
| --- | --- |
| 只想试一下 | 在线阅读器 |
| Windows 桌面使用 | Windows GUI 压缩包 |
| macOS 桌面使用 | macOS DMG |
| Linux 服务器或 SSH 使用 | CLI 二进制 |
| NAS / 群晖 / 飞牛 / CasaOS | Docker |
| 已安装 Go | `go install` |
| 想参与开发 | 源码构建 |

## 官网与下载

如果 GitHub 访问不稳定，可以优先使用官网：

```text
https://comigo.xyz/
```

## Windows

下载地址：

```text
https://comigo.xyz/yumenaka/comigo/releases/download/latest/Comigo_Windows_x86_64.zip
```

Windows 托盘完整包：

```text
https://comigo.xyz/yumenaka/comigo/releases/download/latest/comigo_latest_Windows_x86_64_full.zip
```

解压后运行程序。如果 Windows 弹出安全提示，需要确认这是你从项目 release 下载的程序后再继续。

Windows 11 中，文件可以通过“右键 -> 打开方式 -> ComiGo”打开；文件夹可以通过“右键 -> 显示更多选项 -> 使用 Comigo 打开”添加为书库。

## macOS

下载地址：

```text
https://comigo.xyz/yumenaka/comigo/releases/download/latest/Comigo.dmg
```

Intel Mac 和 Apple Silicon Mac 都优先使用 DMG。命令行用户也可以下载对应架构的 CLI 二进制。

## Linux

Linux 用户通常有两种选择：

- 下载 release 中对应架构的二进制。
- 使用 Docker。

常见架构选择：

| 设备 | 架构 |
| --- | --- |
| 普通 x86_64 电脑或服务器 | `Linux_x86_64` |
| ARM64 服务器、部分 NAS、树莓派 64 位系统 | `Linux_arm64` |
| 较旧 ARM 设备 | `Linux_armv7` |

## 一键安装脚本

中国大陆网络环境可以使用镜像脚本：

```bash
bash <(curl -s https://comigo.xyz/get.sh) --cn
```

安装脚本也支持指定版本：

```bash
bash <(curl -s https://comigo.xyz/get.sh) --cn --version v1.2.22
```

不指定版本时，默认安装最新版。

也可以使用 GitHub 原始脚本：

```bash
bash <(curl -s https://raw.githubusercontent.com/yumenaka/comigo/master/get.sh)
```

## Go 安装

如果本机已经安装 Go：

```bash
go install github.com/yumenaka/comigo/cmd/comi@latest
```

安装后确认 `GOPATH/bin` 或 `GOBIN` 已经加入 `PATH`，然后运行：

```bash
comi --help
```

## 内置升级

v1.2.22 之后的 CLI 版本支持内置升级命令：

```bash
comi -u
```

如果你用的是较旧版本，建议先用安装脚本或 release 手动更新一次。

## 从源码构建

开发者可以从源码构建：

```bash
git clone https://github.com/yumenaka/comigo.git
cd comigo
bun install
bun run dev
go run main.go
```

修改模板时需要重新生成：

```bash
templ fmt ./templ
templ generate
```

修改在线阅读器 WASM 相关资源时需要重新构建：

```bash
bun run build:wasm
```
