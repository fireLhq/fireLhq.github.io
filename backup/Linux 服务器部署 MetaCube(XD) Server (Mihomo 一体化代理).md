# Linux 服务器部署 MetaCube(XD) Server

## 前言

此方法适用于无图形化页面的 Linux 服务器，使用 Docker Compose 部署 **MetaCubeXD Server**，以 Ubuntu Server 22.04 环境演示。

该方案将 MetaCubeXD Web 管理界面、配置管理 Agent 和 Mihomo 内核整合在同一个容器中，可以通过浏览器导入订阅、管理配置、切换代理节点，并向其他设备提供 HTTP / SOCKS5 代理服务。

与单独部署 Mihomo 再配置静态面板不同，`metacubexd-server` 镜像已经内置 Mihomo 内核及管理 Agent，部署时不需要另外下载或安装 Mihomo。

> 本文只记录 Docker 部署及使用过程，不包含 Docker Engine 的安装步骤。实际部署时请以 MetaCubeX 官方仓库中的最新说明为准。

## 一. 架构部署

本次部署采用 MetaCubeX 官方提供的 All-in-one Server 镜像：

``` text
ghcr.io/metacubex/metacubexd-server:latest
```

容器内包含：

- MetaCubeXD：浏览器端 Web 管理界面。
- Control Agent：负责配置文件、订阅及 Mihomo 内核管理。
- Mihomo：实际执行代理转发的内核。

服务端口规划如下：

| 端口 | 用途                                    |
| ---- | --------------------------------------- |
| 8080 | Web 管理界面及 Control Agent API        |
| 9090 | Mihomo Clash API / WebSocket            |
| 7890 | Mixed 代理端口，同时支持 HTTP 和 SOCKS5 |

整体访问关系：

``` text
浏览器
  │
  └── http://服务器地址:8080
          │
          └── MetaCubeXD 管理界面
                  │
                  └── http://服务器地址:9090
                          │
                          └── Mihomo API

其他客户端
  │
  └── 服务器地址:7890
          │
          └── Mihomo
                  │
                  └── 当前选择的代理节点
```

> 如果服务器运行在虚拟机中，也可以通过宿主机端口转发访问。例如，将宿主机的本地端口转发到虚拟机对应端口后，在浏览器中使用 `127.0.0.1:8080` 访问即可。此时 `127.0.0.1` 指的是发起访问的本机端口转发入口，并不一定是虚拟机自身的网卡地址。

## 二. 创建工作目录

在 Ubuntu 中创建专门的部署目录：

``` bash
mkdir -p ~/mihomo-server
cd ~/mihomo-server
```

后续的 Compose 文件和环境变量文件都放在这个目录中。

## 三. 下载官方 Compose 配置

使用 MetaCubeX 官方仓库提供的 Compose 示例：

``` bash
curl -fL https://raw.githubusercontent.com/MetaCubeX/metacubexd/main/docs/docker-compose.yml -o compose.yaml
```

该 Compose 配置定义了服务镜像、端口映射、环境变量、数据卷和健康检查。

可以查看下载的配置：

``` bash
cat compose.yaml
```

本次使用的主要配置项如下：

| 配置项           | 值                                           | 说明                       |
| ---------------- | -------------------------------------------- | -------------------------- |
| 镜像             | `ghcr.io/metacubex/metacubexd-server:latest` | MetaCubeXD 一体化服务镜像  |
| 容器名称         | `metacubexd`                                 | 容器名称                   |
| `CONTROL_PORT`   | `8080`                                       | 面板及管理 Agent 端口      |
| `CLASH_API_PORT` | `9090`                                       | Mihomo API 端口            |
| `MIXED_PORT`     | `7890`                                       | HTTP / SOCKS5 混合代理端口 |
| 数据卷           | `metacubexd-data:/data`                      | 保存配置、订阅及运行数据   |
| 重启策略         | `unless-stopped`                             | 除非手动停止，否则自动重启 |

官方 Compose 文件还包含健康检查。容器启动后会通过以下接口检查管理服务状态：

``` text
http://127.0.0.1:8080/api/control/health
```

注意：健康检查返回成功表示 Web 服务和 Control Agent 正常，不等同于已经验证代理节点可用。

## 四. 生成密钥

服务需要使用两个不同的随机密钥：

| 环境变量        | 用途                                    |
| --------------- | --------------------------------------- |
| `CONTROL_TOKEN` | MetaCubeXD Control Agent 的控制接口认证 |
| `CLASH_SECRET`  | Mihomo Clash API 的访问密钥             |

在工作目录下生成 `.env`：

``` bash
cat > .env <<EOF
CONTROL_TOKEN=$(openssl rand -hex 32)
CLASH_SECRET=$(openssl rand -hex 32)
TZ=Asia/Shanghai
EOF
```

限制文件权限，避免其他普通用户读取：

``` bash
chmod 600 .env
```

查看密钥：

``` bash
cat .env
```

**注意：不要将 `.env` 文件上传到公开代码仓库，也不要将密钥发送给他人。**

两个密钥不能混用：

-   `CONTROL_TOKEN` 供同源的管理界面与 Control Agent 通信使用。
-   `CLASH_SECRET` 用于连接 Mihomo API，在 Web 管理界面的后端连接设置中填写。

`CONTROL_TOKEN` 并不是 Web 页面登录密码，也不代表 Web 页面本身已经有访问认证。

## 五. 下载镜像并启动容器

拉取官方镜像：

``` bash
sudo docker pull ghcr.io/metacubex/metacubexd-server:latest
```

检查镜像：

``` bash
sudo docker images
```

查看镜像操作系统和架构：

``` bash
sudo docker image inspect ghcr.io/metacubex/metacubexd-server:latest --format '{{.Os}}/{{.Architecture}}'
```

本次测试服务器返回：

``` text
linux/amd64
```

启动前，可以先检查 Compose 配置是否能正确解析：

``` bash
sudo docker compose config
```

确认没有错误后启动：

``` bash
sudo docker compose up -d
```

查看容器状态：

``` bash
sudo docker compose ps
```

正常启动后，状态应为 `Up`，健康检查通过后会显示 `healthy`。

查看最近的运行日志：

``` bash
sudo docker compose logs --tail=100
```

本次启动日志中出现了以下信息：

``` text
[kernel] starting bundled mihomo on boot…
[profiles] auto-update scheduler started
Listening on http://[::]:8080
[kernel] running (pid 20)
```

这表明内置 Mihomo 内核已经启动。

## 六. 检查服务状态

在服务器本机执行健康检查：

``` bash
curl http://127.0.0.1:8080/api/control/health
```

正常时返回：

``` json
{"ok":true}
```

检查端口监听：

``` bash
sudo ss -lntp | grep -E '8080|9090|7890'
```

如果使用 Docker 默认端口映射，通常可以看到三个端口均在监听。

也可以再次查看容器状态：

``` bash
sudo docker compose ps
```

## 七. 访问 Web 管理界面

浏览器打开：

``` text
http://服务器地址:8080
```

如果使用虚拟机端口转发，则填写宿主机转发后的地址，例如：

``` text
http://127.0.0.1:8080
```

MetaCubeXD Server 的一体化服务会自动提供 Control Agent，正常情况下不需要单独创建 Web 用户，也不需要把 `CONTROL_TOKEN` 当作网页登录密码输入。首次打开面板后，需要连接 Mihomo 后端。

连接参数：

| 项目               | 填写内容                       |
| ------------------ | ------------------------------ |
| 后端地址           | `http://服务器地址:9090`       |
| 密钥               | `.env` 文件中的 `CLASH_SECRET` |
| 携带凭据（Cookie） | 通常不勾选                     |

如图所示：

<img width="1920" height="933" alt="1" src="https://github.com/user-attachments/assets/dc826651-1ae4-42b5-b232-3169e9f36fef" />

如果通过端口转发访问虚拟机，后端地址也应使用对应的本地转发地址，例如：

``` text
http://127.0.0.1:9090
```

这里的地址应与实际端口转发配置一致。

获取 `CLASH_SECRET`：

``` bash
grep '^CLASH_SECRET=' .env
```

复制等号后面的完整随机字符串，粘贴到面板的密钥输入框中。

常见问题：

-   **提示 `secret 被拒绝`**：检查是否填写了正确的 `CLASH_SECRET`，不要填写 `CONTROL_TOKEN`，也不要直接输入单词 `secret`。
-   **连接地址无法访问**：检查后端地址、端口转发及服务器端口监听情况。
-   **跨域错误**：如果面板和 Mihomo API 使用不同源，可能还需要在 Mihomo 配置中设置合适的 `external-controller-cors`。同源或正确配置的端口转发环境通常不需要额外处理。

连接成功后，面板即可显示 Mihomo 的运行状态和管理功能。

<img width="1920" height="933" alt="2" src="https://github.com/user-attachments/assets/8c8cb91f-4e40-4e84-a5c2-c5500855fbe2" />

## 八. 导入订阅并激活配置

连接到一体化后端后，可以使用 MetaCubeXD 提供的配置管理功能。

一般操作流程：

1.  进入配置文件或 Profiles 管理页面。
2.  选择通过 URL 导入配置。
3.  粘贴 Clash / Mihomo 兼容的订阅链接。
4.  等待服务端获取订阅配置。
5.  检查导入的配置内容。
6.  选择需要使用的配置并激活。

<img width="1920" height="933" alt="3" src="https://github.com/user-attachments/assets/7ff11c2c-ec60-4585-a120-8baf3c929f5e" />

一体化 Server 的配置管理功能由服务端 Agent 协助完成，订阅 URL 可以由服务器端拉取，不需要先在 Windows 上下载 YAML，再手动上传到 Linux 服务器。

激活配置后，可以在面板中查看代理组、切换节点、查看连接和日志，并进行节点延迟测试。订阅链接通常包含账户凭据，应当像密码一样保管，不要公开发布。

## 九. 在 Linux 命令行测试代理

本次服务的 Mixed 代理端口为 `7890`，同时支持 HTTP 和 SOCKS5。

### 1. 测试 HTTP 代理

``` bash
curl -x http://127.0.0.1:7890 \
  -sS --max-time 20 \
  https://api.ipify.org

echo
```

如果代理工作正常，会返回当前代理出口 IP。

也可以测试常见网站：

``` bash
curl -x http://127.0.0.1:7890 -I --max-time 20 https://www.google.com
curl -x http://127.0.0.1:7890 -I --max-time 20 https://github.com
curl -x http://127.0.0.1:7890 -I --max-time 20 https://www.youtube.com
```

返回正常的 HTTP 状态码（例如 `200`、`301` 或 `302`）通常说明请求已经成功到达目标站点。

### 2. 测试 SOCKS5 代理

``` bash
curl -x socks5h://127.0.0.1:7890 \
  -sS --max-time 20 \
  https://api.ipify.org

echo
```

这里使用 `socks5h://`，表示域名解析也交由代理处理。

### 3. 测试不同节点

可以在 MetaCubeXD 面板中切换不同代理节点，然后重复执行：

``` bash
curl -x http://127.0.0.1:7890 \
  -sS --max-time 20 \
  https://api.ipify.org

echo
```

对比不同节点返回的出口 IP，即可初步确认节点切换是否生效。

本次实际测试结果：

-   HTTP 代理请求成功。
-   SOCKS5 代理请求成功。
-   两种代理方式均返回出口 IP。
-   Google、GitHub、YouTube 等网站的请求均能正常返回。

这说明当前配置下，HTTP 和 SOCKS5 两种代理协议均可正常使用。

## 十. 其他服务器如何使用代理

如果这台服务器可以被其他服务器访问，客户端可以直接使用其代理地址：

``` text
http://代理服务器地址:7890
```

例如，在另一台 Linux 服务器上临时通过 HTTP 代理访问网站：

``` bash
curl -x http://代理服务器地址:7890 -I https://www.google.com
```

使用 SOCKS5：

``` bash
curl -x socks5h://代理服务器地址:7890 -I https://www.google.com
```

也可以设置当前 Shell 会话的代理环境变量：

``` bash
export HTTP_PROXY="http://代理服务器地址:7890"
export HTTPS_PROXY="http://代理服务器地址:7890"
export ALL_PROXY="socks5h://代理服务器地址:7890"
```

取消代理：

``` bash
unset HTTP_PROXY HTTPS_PROXY ALL_PROXY
unset http_proxy https_proxy all_proxy
```

注意：`127.0.0.1` 只代表客户端自身。如果代理服务运行在另一台服务器上，应填写代理服务器的实际可达地址，而不是客户端自己的回环地址。

## 十一. 常用 Docker Compose 命令

在部署目录 `~/mihomo-server` 中执行：

查看容器状态：

``` bash
sudo docker compose ps
```

查看实时日志：

``` bash
sudo docker compose logs -f
```

查看最近 100 行日志：

``` bash
sudo docker compose logs --tail=100
```

重启服务：

``` bash
sudo docker compose restart
```

停止并移除容器及 Compose 网络：

``` bash
sudo docker compose down
```

重新启动：

``` bash
sudo docker compose up -d
```

拉取最新镜像并重新创建容器：

``` bash
sudo docker compose pull
sudo docker compose up -d
```

**注意：** `docker compose down` 默认不会删除命名数据卷。不要随意添加 `-v` 参数，否则可能删除保存订阅、配置和运行数据的持久化卷。

## 十二. 数据持久化说明

Compose 配置中使用了命名卷：

``` yaml
volumes:
  - metacubexd-data:/data
```

`/data` 用于保存配置管理和内核运行所需的数据，包括配置文件、订阅资料及缓存等。

因此，普通容器重建或执行 `docker compose down` 后，数据卷仍会保留。只要不主动删除该卷，重新启动服务时就可以继续使用原有数据。

## 十三. 部署说明与注意事项

1.  本方案使用的是 `metacubexd-server` 一体化镜像，不是仅提供静态网页的 `metacubexd` 镜像。
2.  Web 管理端口为 `8080`，Mihomo API 为 `9090`，代理端口为 `7890`。
3.  `CONTROL_TOKEN` 和 `CLASH_SECRET` 用途不同，不能混用。
4.  `.env` 和订阅链接都可能包含敏感凭据，不应提交到公开仓库。
5.  本文记录的是实验环境中的安装和代理连通性测试过程。真实公网服务器的端口暴露、访问控制、防火墙及 HTTPS 反向代理配置，需要根据实际网络环境另行设计和验证；本文不将实验环境的测试结果视为公网安全部署方案。

## 官方资料

-   MetaCubeX 项目仓库：<https://github.com/MetaCubeX/metacubexd>
-   官方 Docker Compose 示例：<https://github.com/MetaCubeX/metacubexd/blob/main/docs/docker-compose.yml>
-   官方 README：<https://github.com/MetaCubeX/metacubexd/blob/main/README.md>