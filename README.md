# LM Studio + SearXNG + Open WebUI 一键部署教程

> 适用于 macOS，中国大陆网络环境优化。本文档记录了完整的部署流程，可逐条命令执行来复现。

---

## 一、架构概览

```
┌──────────────────────────────────────────────────────┐
│                     宿主机 (macOS)                     │
│                                                      │
│  ┌─────────────┐   ┌──────────────────────────────┐  │
│  │  LM Studio  │   │        Docker 容器组           │  │
│  │             │   │                              │  │
│  │  :1234      │◄──│  ┌──────────────────────┐    │  │
│  │  (LLM API)  │   │  │    Open WebUI         │    │  │
│  └─────────────┘   │  │    :3000              │    │  │
│                    │  │    前端 Chat UI        │    │  │
│                    │  └────────┬─────────────┘    │  │
│                    │           │                   │  │
│                    │  ┌────────▼─────────────┐    │  │
│                    │  │    SearXNG             │    │  │
│                    │  │    :8080              │    │  │
│                    │  │    元搜索引擎          │    │  │
│                    │  └────────┬─────────────┘    │  │
│                    │           │                   │  │
│                    │  ┌────────▼─────────────┐    │  │
│                    │  │    Valkey (Redis)      │    │  │
│                    │  │    缓存层              │    │  │
│                    │  └──────────────────────┘    │  │
│                    └──────────────────────────────┘  │
└──────────────────────────────────────────────────────┘
```

**核心链路：**

1. **Open WebUI** (Chat UI) → 调用 **LM Studio** (本地 LLM API) 进行对话
2. **Open WebUI** → 调用 **SearXNG** 进行联网搜索，将搜索结果注入 LLM 上下文
3. **SearXNG** → 聚合 **百度** + **必应** 搜索结果 → 使用 **Valkey(Redis)** 缓存

---

## 二、前置准备

### 2.1 安装 LM Studio

1. 从官网下载：`https://lmstudio.ai/`
2. 安装后将 `LM Studio.app` 拖入 `/Applications/`
3. 在 LM Studio 中下载模型（推荐 `qwen2.5-7b-instruct` 或其他中文模型）
4. 启动 LM Studio，进入 **Developer** 标签页
5. 开启 Local Server，默认端口 `1234`
6. 确认 API 可用：

```bash
curl http://localhost:1234/v1/models
```

### 2.2 安装 Docker Desktop

1. 从官网下载：`https://www.docker.com/products/docker-desktop/`
2. 安装并启动 Docker Desktop
3. 确认 Docker 可用：

```bash
docker --version
docker compose version
```

---

## 三、一键部署

### 3.1 准备项目目录

```bash
# 创建项目目录
mkdir -p ~/searxng_lmstudio
cd ~/searxng_lmstudio

# 将以下文件放入当前目录：
#   - docker-compose.yml   (Docker Compose 编排配置)
#   - settings.yml         (SearXNG 搜索引擎配置)
#   - mcp.json            (LM Studio MCP 工具配置)
```

### 3.2 启动所有服务

```bash
# 一键启动所有容器
docker compose up -d

# 查看运行状态
docker compose ps
```

### 3.3 验证服务

```bash
# 检查 SearXNG 是否正常运行
curl http://localhost:8080/search?q=test&format=json

# 检查 Open WebUI 是否可访问
curl http://localhost:3000

# 检查容器日志
docker compose logs -f
```

### 3.4 访问

| 服务 | 地址 |
|------|------|
| Open WebUI (Chat) | `http://localhost:3000` |
| SearXNG (搜索) | `http://localhost:8080` |

---

## 四、配置详解

### 4.1 `settings.yml` — SearXNG 核心配置

**反 429 限制的关键配置：**

| 配置项 | 值 | 说明 |
|--------|-----|------|
| `server.limiter` | `false` | **最重要** — 关闭请求速率限制，避免 429 Too Many Requests |
| `server.public_instance` | `false` | 非公开实例，减少安全限制 |
| `bot_detection.enabled` | `false` | 关闭机器人检测，避免误拦截 |
| `outgoing.request_timeout` | `6.0` | 全局请求超时 6 秒，避免长时间阻塞 |
| `engines[].timeout` | `5.0` | 单引擎超时 5 秒 |

**搜索引擎配置：**

- 仅启用 `baidu` 和 `bing`（中国用户友好，无需代理）
- 默认语言 `zh-CN`
- 自动补全用 `baidu`
- 输出格式支持 `html` 和 `json`

### 4.2 `docker-compose.yml` — 容器编排

**三个核心服务：**

1. **redis** (Valkey 8 Alpine) — 缓存层
2. **searxng** (SearXNG latest) — 搜索引擎
3. **open-webui** (Open WebUI main) — Chat 前端

**关键网络配置：**

- SearXNG 与 Open WebUI 通过 Docker 内部网络 `searxng-network` 互通
- Open WebUI 通过 `host.docker.internal:1234` 访问宿主机上的 LM Studio
- `extra_hosts` 配置确保 macOS 上 DNS 解析正确

### 4.3 `mcp.json` — LM Studio MCP 配置

此文件应放置到 `~/.lmstudio/mcp.json`：

```bash
cp mcp.json ~/.lmstudio/mcp.json
```

MCP 服务 `searxng-search` 让 LM Studio 中的模型可以通过 `npx @jharding_npm/mcp-server-searxng` 直接调用 SearXNG 进行联网搜索。

---

## 五、在 Open WebUI 中配置搜索

1. 打开 `http://localhost:3000`
2. 进入 **管理员面板** → **设置** → **联网搜索**
3. 确认搜索引擎选择 **SearXNG**
4. SearXNG 地址应为 `http://searxng:8080`（容器内部网络地址）

---

## 六、常用运维命令

```bash
# 查看所有容器状态
docker compose ps

# 查看日志
docker compose logs -f searxng
docker compose logs -f open-webui

# 重启某个服务
docker compose restart searxng

# 更新镜像
docker compose pull
docker compose up -d

# 停止所有服务
docker compose down

# 完全清理（删除数据卷）
docker compose down -v
```

---

## 七、故障排查

### 7.1 搜索返回空结果

```bash
# 检查 SearXNG 日志
docker compose logs searxng | tail -50
```

常见原因：
- 搜索引擎超时 → 在 `settings.yml` 中增大 `timeout`
- 网络不通 → 检查 Docker 网络 `docker network ls`

### 7.2 Open WebUI 无法连接 LM Studio

```bash
# 确认 LM Studio 正在运行
curl http://localhost:1234/v1/models

# 确认 host.docker.internal 解析
docker exec open-webui ping -c 2 host.docker.internal
```

### 7.3 出现 429 Too Many Requests

检查 `settings.yml` 中的 `server.limiter` 是否为 `false`。

### 7.4 端口冲突

```bash
# 检查端口占用
lsof -i :8080
lsof -i :3000
```

如果冲突，修改 `docker-compose.yml` 中的端口映射，例如 `"8081:8080"`。

---

## 八、目录结构

```
searxng_lmstudio/
├── docker-compose.yml    # 一键部署编排文件
├── settings.yml          # SearXNG 搜索引擎配置
├── mcp.json              # LM Studio MCP 工具配置
├── DEPLOY.md             # 本部署教程
├── redis-data/           # Redis 持久化数据 (自动生成)
└── open-webui-data/      # Open WebUI 数据 (聊天记录等，自动生成)
```

---

## 九、技术要点总结

| 要点 | 说明 |
|------|------|
| **为什么关闭 limiter** | SearXNG 默认启用 rate limiter，频繁搜索会返回 429。关闭后由后端自行控制频率 |
| **为什么用百度+必应** | Google 在国内需要代理，百度/必应可直接访问，且中文搜索效果好 |
| **为什么超时设 6 秒** | 国内网络请求百度/必应通常 2-4 秒，6 秒足够覆盖大部分场景 |
| **host.docker.internal** | macOS Docker 特有的宿主机地址，用于容器访问宿主机服务（LM Studio） |
| **Valkey 替代 Redis** | Valkey 是 Redis 的兼容替代品，完全兼容 Redis 协议，无需修改代码 |
