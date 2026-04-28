# 10 常见问题

## 手机打不开电脑上的 ComiGo

按顺序检查：

1. 电脑和手机是否在同一局域网。
2. 启动时是否用了 `--local`。
3. 是否监听了 `0.0.0.0`。
4. 系统防火墙是否放行端口。
5. 路由器是否开启了 AP 隔离或访客网络隔离。

可以尝试：

```bash
comi --host 0.0.0.0 -p 1234 /path/to/books
```

## 书库里没有显示某些漫画

常见原因：

- 文件夹层级超过 `MaxScanDepth`。
- 图片数量少于 `MinImageNum`。
- 文件扩展名不受支持。
- 压缩包损坏或加密。
- 目录被排除。

可以尝试调大扫描深度：

```bash
comi --max-depth 8 /path/to/books
```

如果你是通过 Windows 右键菜单添加文件夹，还要确认这个文件夹的上级目录是否已经被添加为书库。已经在书库中的子文件夹和文件不会再被单独重复添加。

## ZIP 里的文件名乱码

旧压缩包可能不是 UTF-8 文件名。

中文旧 ZIP 可尝试：

```bash
comi --zip-encode gbk /path/to/books
```

日文旧 ZIP 可尝试：

```bash
comi --zip-encode shiftjis /path/to/books
```

## 反向代理后页面资源 404

如果访问地址是：

```text
https://example.com/comigo/
```

启动时必须设置：

```bash
comi --base-path /comigo /path/to/books
```

配置文件中则是：

```toml
BasePath = "/comigo"
```

同时确认反向代理没有剥掉 `/comigo` 路径前缀。

## 在线阅读器提示 WASM 错误

普通用户先尝试：

- 刷新页面。
- 清理站点缓存。
- 使用 release 版本或线上 `https://comigo.xyz/reader`。

开发者如果从源码运行，修改 WASM 相关代码后需要重新构建：

```bash
bun run build:wasm
```

## 在线阅读器为什么没有阅读历史和同步翻页

在线阅读器只在浏览器本地打开文件，不连接你的 ComiGo 书库服务。它的优点是无需安装、不会上传文件；代价是没有服务器版的阅读历史、书签同步和多设备同步翻页。

如果你需要这些能力，应使用服务器版 ComiGo，把目录作为书库启动。

## 端口被占用

换一个端口：

```bash
comi -p 8080 /path/to/books
```

如果使用开发热重载工具，默认端口被占用时可能会自动切换到随机可用端口。

## 上传功能不想开放

关闭上传：

```bash
comi --enable-upload=false /path/to/books
```

或启用只读模式：

```bash
comi --read-only /path/to/books
```

公网或多人访问时建议同时设置账号密码。

## 大压缩包打开慢或占内存

压缩包需要解析和读取图片。特别大的文件可能会受 CPU、磁盘和浏览器内存影响。

建议：

- 用服务器版书库模式代替在线阅读器。
- 开启缓存。
- 避免在移动浏览器里直接打开超大压缩包。
- 检查压缩包是否包含过多非图片文件。

## 配置改了没有生效

检查配置来源优先级：

- 命令行参数。
- 环境变量。
- 配置文件。

长期部署时建议固定一种配置方式，避免同一个选项同时写在命令行和配置文件里。

## 如何查看版本

运行：

```bash
comi --version
```

或查看 Web 设置页面中的服务器信息。

## 如何升级

新版本 CLI 可以尝试：

```bash
comi -u
```

也可以重新运行安装脚本：

```bash
bash <(curl -s https://comigo.xyz/get.sh) --cn
```

需要固定版本时：

```bash
bash <(curl -s https://comigo.xyz/get.sh) --cn --version v1.2.22
```
