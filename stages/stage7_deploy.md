---
name: stage7_deploy
description: 阶段7 - 部署上线。DevOps Agent完成Docker镜像构建、CI/CD配置和部署。
---

# Stage 7：部署上线（Deployment）

## 负责人

**DevOps Agent**

## 输入

- `backend/`（阶段4输出）
- `frontend/`（阶段5输出）
- `qa_report.json`（阶段6输出，必须通过门禁）

## 输出

- `Dockerfile`（后端）
- `docker-compose.yml`
- `frontend.Dockerfile`
- CI/CD 配置文件
- 部署文档
- 线上验证报告

## 前置条件

QA 报告必须满足：
- ✅ Critical = 0
- ✅ Major < 3

不满足则阻断部署。

## 执行流程

### 7.1 Docker 配置

#### 后端 Dockerfile

```dockerfile
# backend/Dockerfile
FROM node:20-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

COPY prisma/ ./prisma/
RUN npx prisma generate

COPY src/ ./src/
RUN npm run build

FROM node:20-alpine AS runtime

WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/prisma ./prisma

ENV NODE_ENV=production
ENV PORT=3000

EXPOSE 3000

CMD ["node", "dist/main.js"]
```

#### 前端 Dockerfile

```dockerfile
# frontend.Dockerfile
FROM node:20-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM nginx:alpine AS runtime

COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

#### nginx.conf

```nginx
server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    # 前端路由
    location / {
        try_files $uri $uri/ /index.html;
    }

    # API 代理
    location /api/ {
        proxy_pass http://backend:3000/api/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

#### docker-compose.yml

```yaml
version: '3.8'

services:
  frontend:
    build:
      context: ./frontend
      dockerfile: ../Dockerfile
    ports:
      - "80:80"
    depends_on:
      - backend
    networks:
      - app-network

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://user:password@db:5432/myapp
      - REDIS_URL=redis://cache:6379
      - JWT_SECRET=${JWT_SECRET}
    depends_on:
      - db
      - cache
    networks:
      - app-network

  db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=myapp
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - app-network

  cache:
    image: redis:7-alpine
    networks:
      - app-network

networks:
  app-network:
    driver: bridge

volumes:
  postgres_data:
```

### 7.2 CI/CD 配置

#### GitHub Actions（.github/workflows/deploy.yml）

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  NODE_VERSION: '20'
  PYTHON_VERSION: '3.11'

jobs:
  # ========================================
  # Backend Tests
  # ========================================
  backend-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}

      - name: Install dependencies
        working-directory: backend
        run: npm ci

      - name: Run tests
        working-directory: backend
        run: npm test -- --coverage

      - name: Upload coverage
        uses: codecov/codecov-action@v3

  # ========================================
  # Frontend Build
  # ========================================
  frontend-build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}

      - name: Install dependencies
        working-directory: frontend
        run: npm ci

      - name: Build
        working-directory: frontend
        run: npm run build

      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: frontend-dist
          path: frontend/dist

  # ========================================
  # Docker Build & Push
  # ========================================
  docker:
    runs-on: ubuntu-latest
    needs: [backend-test, frontend-build]
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build and push backend
        uses: docker/build-push-action@v5
        with:
          context: ./backend
          push: true
          tags: ${{ secrets.DOCKER_USERNAME }}/myapp-backend:latest

      - name: Build and push frontend
        uses: docker/build-push-action@v5
        with:
          context: ./frontend
          push: true
          tags: ${{ secrets.DOCKER_USERNAME }}/myapp-frontend:latest

  # ========================================
  # Deploy
  # ========================================
  deploy:
    runs-on: ubuntu-latest
    needs: docker
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Deploy to server
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SERVER_SSH_KEY }}
          script: |
            cd /app
            docker-compose pull
            docker-compose up -d
            docker-compose exec -T backend npm run migrate
            docker-compose exec -T backend npm run seed
```

### 7.3 部署文档

```markdown
# 部署文档 - [项目名称]

## 环境要求

- Docker 20.x+
- Docker Compose 2.x+
- PostgreSQL 15+（如不使用 Docker）
- Redis 7+（如不使用 Docker）

## 快速部署

### 1. 克隆代码
```bash
git clone https://github.com/wyn407473978/myapp.git
cd myapp
```

### 2. 配置环境变量
```bash
cp .env.example .env
# 编辑 .env，填入必要的环境变量
```

### 3. 启动服务
```bash
docker-compose up -d
```

### 4. 初始化数据库
```bash
docker-compose exec backend npm run migrate
docker-compose exec backend npm run seed
```

## 环境变量说明

| 变量名 | 必填 | 说明 | 示例 |
|--------|------|------|------|
| DATABASE_URL | 是 | PostgreSQL 连接串 | postgresql://user:pass@db:5432/myapp |
| REDIS_URL | 是 | Redis 连接串 | redis://cache:6379 |
| JWT_SECRET | 是 | JWT 签名密钥 | random-string |
| NODE_ENV | 否 | 运行环境 | production |
| PORT | 否 | 后端端口 | 3000 |

## 验证部署

### 健康检查
```bash
curl http://localhost/api/v1/health
```

### 查看日志
```bash
docker-compose logs -f backend
docker-compose logs -f frontend
```

## 常见问题

### 数据库迁移失败
```bash
docker-compose exec backend npm run migrate:rollback
docker-compose exec backend npm run migrate
```

### 前端资源加载失败
检查 nginx.conf 中的 proxy_pass 配置是否正确指向后端服务。
```

## 部署检查清单

- [ ] 所有服务启动成功
- [ ] 健康检查通过
- [ ] 数据库迁移完成
- [ ] 前端页面可访问
- [ ] API 接口可调用
- [ ] 关键业务流程验证通过

## 阶段出口条件

- ✅ Docker 镜像构建成功
- ✅ 所有服务启动成功
- ✅ 健康检查通过
- ✅ 关键功能验证通过
- ✅ 记录到 `memory/YYYY-MM-DD-deploy.md`
- ✅ 发送部署通知

## 负责 Agent

- DevOps Agent（`dmx-multi-agent-engineering` 中的 DevOps 配置）
