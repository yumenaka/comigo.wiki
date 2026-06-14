# 06 配置文件

ComiGo 的配置文件是 TOML 格式，常用文件名是 `config.toml`。

你可以通过三种方式配置：

- 命令行参数，例如 `--port 8080`。
- 环境变量，例如 `COMIGO_PORT=8080`。
- 配置文件，例如 `config.toml`。

命令行参数适合临时启动；配置文件适合长期运行；Docker 和 systemd 中通常使用环境变量。

## 配置文件位置

可以用 `--config` 指定配置文件：

```bash
comi --config /path/to/config.toml /path/to/books
```

如果没有指定，ComiGo 会按运行环境寻找或创建配置目录。Docker 中也可以通过 `COMIGO_CONFIG_DIR` 指定配置目录。

## 最小配置示例

```toml
Port = 1234
Host = "0.0.0.0"
StoreUrls = ["/data/books"]
```

启动：

```bash
comi --config config.toml
```

## 常用配置项

| 配置项 | 说明 |
| --- | --- |
| `Port` | Web 服务端口 |
| `Host` | 监听地址 |
| `DisableLAN` | 禁止局域网访问 |
| `BasePath` | 反向代理子路径，例如 `/comigo` |
| `OpenBrowser` | 启动后自动打开浏览器 |
| `StoreUrls` | 书库路径或远程书库地址 |
| `MaxScanDepth` | 扫描目录最大深度 |
| `MinImageNum` | 识别为图片书籍所需的最少图片数 |
| `AutoRescanIntervalMinutes` | 自动重新扫描间隔 |
| `Username` | 登录用户名 |
| `Password` | 登录密码 |
| `EnableUpload` | 是否启用上传 |
| `ReadOnlyMode` | 只读模式 |
| `EnablePlugin` | 是否启用插件 |
| `UseCache` | 是否使用缓存 |
| `CacheDir` | 缓存目录 |
| `ClearCacheExit` | 退出时清理缓存 |
| `ZipFileTextEncoding` | ZIP 文件名编码 |

## 完整示例

```toml
Port = 1234
Host = "0.0.0.0"
BasePath = ""
OpenBrowser = false

StoreUrls = [
  "/data/books"
]

MaxScanDepth = 5
MinImageNum = 1
AutoRescanIntervalMinutes = 0

Username = "admin"
Password = "change_me"
EnableUpload = true
ReadOnlyMode = false
```

## 远程书库配置

`StoreUrls` 可以包含本地路径，也可以包含远程地址。

```toml
StoreUrls = [
  "/data/books",
  "https://user:password@host/comigo",
  "smb://workgroup;user:password@server/share/books",
  "sftp://user:password@host/path",
  "webdav://host/path",
  "s3://endpoint/bucket/prefix"
]
```

`http://` 或 `https://` 地址表示另一个 ComiGo 服务主页，支持账号密码和 base path。

新手建议先用本地路径确认功能正常，再添加远程书库。远程协议会受到网络、权限和服务器配置影响，排查成本比本地目录更高。

## ZIP 文件名乱码

有些旧 ZIP 使用非 UTF-8 文件名。可以尝试：

```bash
comi --zip-encode gbk /path/to/books
```

日文旧压缩包可以尝试：

```bash
comi --zip-encode shiftjis /path/to/books
```
