# SearXNG

[SearXNG](https://docs.searxng.org/) 是一个自托管的元搜索引擎，聚合多个搜索引擎结果、保护隐私、可自定义。

本项目用 Docker Compose 在本地运行 SearXNG，默认访问地址：<http://localhost:8080>。

---

## 1. 安装 Docker（macOS）

若尚未安装 Docker Desktop：

```bash
brew install --cask docker
```

安装完成后从「应用程序」打开 Docker，等待菜单栏出现 Docker 图标并显示为运行状态。

---

## 2. 启动 SearXNG

在项目根目录执行：

```bash
docker compose up -d
```

- **用途**：以后台方式启动 `docker-compose.yml` 中定义的 SearXNG 服务（`-d` 即 detached，不占用当前终端）。
- 首次运行会拉取 `searxng/searxng:latest` 镜像，稍等完成即可。

---

## 3. 查看运行状态

```bash
docker-compose ps
```

- **用途**：列出本项目的容器及其状态（Up/Exit）、端口映射等。确认 `searxng` 为 `Up` 即表示服务已就绪。

也可使用新版命令：`docker compose ps`（无连字符）。

---

## 4. 访问与停止

- **访问**：浏览器打开 <http://localhost:8080> 即可使用搜索。
- **停止服务**：在项目根目录执行  
  `docker compose down`  
  或  
  `docker-compose down`。

配置文件位于 `searxng/settings.yml`，按需修改后重启容器即可生效（`docker compose up -d` 会重新创建容器）。
