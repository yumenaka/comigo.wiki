# 07 Docker 部署

Docker 适合 NAS、服务器、群晖、飞牛、CasaOS、Unraid 或长期运行的家庭书库。

## 最短启动命令

```bash
docker run -d \
  --name comigo \
  -p 1234:1234 \
  -v /path/to/your/books:/data \
  yumenaka/comigo:latest
```

启动后访问：

```text
http://服务器IP:1234
```

把 `/path/to/your/books` 换成你的漫画目录。

## 推荐挂载配置目录

长期使用建议同时挂载配置目录，方便备份配置和插件。

```bash
docker run -d \
  --name comigo \
  -p 1234:1234 \
  -v /path/to/your/books:/data \
  -v /path/to/comigo-config:/root/.config/comigo \
  yumenaka/comigo:latest
```

## 设置账号密码

如果服务会被家人以外的人访问，建议设置账号密码：

```bash
docker run -d \
  --name comigo \
  -p 1234:1234 \
  -v /path/to/your/books:/data \
  -e COMIGO_USERNAME=admin \
  -e COMIGO_PASSWORD=your_secure_password \
  yumenaka/comigo:latest
```

## 常用环境变量

| 环境变量 | 说明 | 常见值 |
| --- | --- | --- |
| `COMIGO_PORT` | 服务端口 | `1234` |
| `COMIGO_USERNAME` | 登录用户名 | `admin` |
| `COMIGO_PASSWORD` | 登录密码 | 自己设置 |
| `COMIGO_ENABLE_UPLOAD` | 启用上传 | `true` / `false` |
| `COMIGO_LANGUAGE` | 语言 | `auto` / `zh` / `en` / `ja` |
| `COMIGO_DEBUG` | 调试模式 | `false` |
| `COMIGO_MAX_DEPTH` | 最大扫描深度 | `5` |
| `COMIGO_MIN_IMAGE` | 最少图片数 | `1` |
| `COMIGO_CONFIG_DIR` | 配置目录 | `/root/.config/comigo` |

## docker compose

仓库里有示例：

```text
sample/docker/docker-compose.yml
```

启动：

```bash
cd sample/docker
docker-compose up -d
```

查看日志：

```bash
docker-compose logs -f
```

停止：

```bash
docker-compose down
```

## 反向代理子路径

如果你希望通过类似下面的地址访问：

```text
https://example.com/comigo/
```

ComiGo 需要设置 `--base-path /comigo` 或对应配置项 `BasePath = "/comigo"`。反向代理只负责把这个路径转发给 ComiGo，不要把路径剥掉。

Docker 示例中也包含 Nginx 二级目录反代：

```text
sample/docker/nginx/nginx.conf
```

## 更新镜像

常见更新流程：

```bash
docker pull yumenaka/comigo:latest
docker stop comigo
docker rm comigo
docker run -d --name comigo -p 1234:1234 -v /path/to/your/books:/data yumenaka/comigo:latest
```

如果你挂载了配置目录和书库目录，删除容器不会删除你的漫画文件和配置文件。

