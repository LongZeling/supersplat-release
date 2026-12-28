# SuperSplat Docker 部署包

开源 3D Gaussian Splat 编辑器 [SuperSplat](https://github.com/playcanvas/supersplat)（MIT 协议）的 Docker 打包，纯静态站点 + nginx，零运行时依赖，可在完全离线内网运行。

> 镜像已验证：HTTP 200 / gzip 生效 / 静态资源缓存头正确 / `.splat` MIME 正确 / HEALTHCHECK healthy / tar 重新 load 成功。

## 文件说明

| 文件 | 用途 |
|---|---|
| `supersplat.tar` | **主交付物**：经典 docker save 格式镜像包（约 29MB，所有 Docker 版本兼容），`docker load -i supersplat.tar` |
| `supersplat-oci.tar` | 备份：OCI 布局格式（供只支持新格式的平台使用，一般用不到） |
| `Dockerfile` | 镜像构建文件（nginx-unprivileged + 预构建 dist） |
| `Dockerfile.build` | 完整从源码构建的多阶段 Dockerfile（CI 用） |
| `nginx.conf` | nginx 站点配置（容器内监听 8080） |
| `docker-compose.yml` | 一键部署 |
| `convert-to-docker.mjs` | OCI→经典格式转换脚本（已用过，供将来重新导出时复用） |
| `dist/` | 构建好的静态文件 |
| `src/` | SuperSplat 源码（playcanvas/supersplat，MIT） |
| `server/` | Go 静态服务器备选方案（registry 不可达时的 Plan B，未启用） |

## 部署到 ovx / 任意 Docker 环境

```bash
# 1. 加载镜像（离线环境直接传 tar 包）
docker load -i supersplat.tar

# 2. 启动（容器内端口是 8080）
docker run -d --name supersplat -p 8080:8080 --restart unless-stopped supersplat:latest

# 或使用 compose
docker compose up -d

# 3. 访问
浏览器打开 http://<主机IP>:8080
```

- 中文界面：URL 加 `?locale=zh`，例如 `http://主机:8080/?locale=zh`
- **环境自检**：访问 `http://主机:8080/gpu-check.html` 可检测浏览器 WebGL2/WebGPU 状态，5 秒确认环境是否可用（WebGPU 不可用时 SuperSplat 自动回退 WebGL2，核心编辑功能不受影响；仅「Save Scene (SOG)」等少数高级导出需要 WebGPU）
- **内置示例数据**：`http://主机:8080/samples/a_hammer.splat`（锤子）和 `a_wooden_post.splat`（木桩），内网无外网时下载这两个文件拖入页面即可测试
- 在 ovx 平台上：上传/加载镜像 → 创建容器 → 容器端口 8080 映射到平台端口 → 访问。

## 使用说明

- 拖入 `.ply` / `.splat` / `.spz` / `.ksplat` 文件即可编辑（全部在浏览器本地处理，数据不出服务器）。
- 「Save to Hub」等云功能依赖 playcanvas.com，内网不可用，不影响核心编辑。
- 剪贴板、文件系统等浏览器高级 API 需要 HTTPS 或 localhost 环境；如内网用 http 域名访问时这些功能受限，建议在 ovx 上配置 HTTPS 入口（证书层在平台侧加即可，镜像本身无需改动）。
- 大文件（>100MB）建议 `--shm-size=2g` 之类调整浏览器宿主机内存，服务器端只需承担静态文件传输。

## 重新构建（可选）

```bash
# 方式一：本地已有 dist（离线可用）
cd src && npm ci && npm run build && cp -r dist ../dist
cd .. && docker build -t supersplat:latest .

# 方式二：完全从源码构建（需要网络）
cd src && docker build -f ../Dockerfile.build -t supersplat:latest .

# 导出镜像
docker save supersplat:latest -o supersplat.tar
```

> 注：基础镜像 `nginx-unprivileged` 取自 ghcr.io（nginxinc 官方组织镜像），因 Docker Hub 在部分网络环境不可达。若你所在网络 Docker Hub 可达，可把 Dockerfile 中 `FROM` 改回 `nginx:1.27-alpine` 并将端口改回 80。

## 重新构建（可选）

```bash
# 方式一：本地已有 dist（离线可用）
cd src && npm ci && npm run build && cp -r dist ../dist
cd .. && docker build -t supersplat:latest .

# 方式二：完全从源码构建（需要网络）
cd src && docker build -f ../Dockerfile.build -t supersplat:latest .

# 导出镜像
docker save supersplat:latest -o supersplat.tar
```
