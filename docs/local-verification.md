# 在 Windows 上验证 AI Flow

在仓库根目录打开 PowerShell，使用 Node.js 22（已验证 22.23.4）和项目指定的 pnpm 10.26.2。Node.js 26.13.1 下，当前版本的 Qdrant 客户端未能通过连接检查。

## 用 Docker 准备临时数据库

先启动 Docker Desktop。以下命令复用本机已有的两个镜像，只监听本机地址。测试数据存放在容器的临时文件系统中，停止容器后会清空。请勿用于保存正式数据。

```powershell
$env:POSTGRES_PASSWORD = [guid]::NewGuid().ToString('N')
$env:JWT_SECRET = [guid]::NewGuid().ToString('N')
$env:DATABASE_URL = "postgresql://flow_verify:$($env:POSTGRES_PASSWORD)@127.0.0.1:55438/postgres"
$env:QDRANT_URL = 'http://127.0.0.1:56338'
$env:QDRANT_TEST_URL = $env:QDRANT_URL

docker run --detach --rm --pull never --name aiflow-check-pg --tmpfs /var/lib/postgresql -e POSTGRES_USER=flow_verify -e POSTGRES_PASSWORD -e POSTGRES_DB=postgres -p 127.0.0.1:55438:5432 postgres:18
docker run --detach --rm --pull never --name aiflow-check-qdrant --tmpfs /qdrant/storage -e QDRANT__TELEMETRY_DISABLED=true -p 127.0.0.1:56338:6333 qdrant/qdrant:latest
```

## 安装、建表和测试

在同一个 PowerShell 窗口中执行。三个应用共享数据库，只需要用 workflow 的迁移建表。构建时会自动生成三个 Prisma 客户端。

```powershell
corepack pnpm install --frozen-lockfile
corepack pnpm -C apps/workflow exec prisma migrate deploy
corepack pnpm build --concurrency=1
corepack pnpm typecheck
corepack pnpm --filter @aiflow-demo/ai-engine test
```

## 启动四个服务

以下命令在同一个终端启动两个前端和两个后端。保持窗口打开，访问 [工作流登录页](http://localhost:3000/account/login)、[应用首页](http://localhost:3001/) 和 [插件列表](http://localhost:3101/api/plugin-market/v1/plugins)。工作流 API 为 `POST http://localhost:3100/api/v1/apps/run`，调用时需提供已发布应用的 API Key。

```powershell
corepack pnpm --parallel --filter "./apps/*" run start
```

使用 Ctrl+C 停止应用。确认无需保留临时数据后，停止本次测试的容器。

```powershell
docker stop aiflow-check-pg aiflow-check-qdrant
```
