# 闪击の业务 v2.0（可移植版）

游戏周边业务下单系统，已脱离飞书 aPaaS 平台，可独立部署到任何支持 Node.js 的服务器。

## 技术栈

- 前端：React 19 + TypeScript + Vite 7 + Tailwind CSS 4
- 后端：NestJS 10 + Drizzle ORM + PostgreSQL
- 认证：JWT（X-App-Auth-Token 头）+ 自建账号体系
- 部署：Docker / Docker Compose

## 目录结构

```
client/                 前端源码（index.html / public / src）
server/                 后端源码（main.ts / modules / database）
shared/                 前后端共享类型
scripts/init.sql        数据库建表脚本
Dockerfile
docker-compose.yml
.env.example
```

## 一、本地开发

环境要求：Node.js 20+，PostgreSQL 14+。

```bash
npm install
createdb shanji
psql -d shanji -f scripts/init.sql
cp .env.example .env      # 填写 DATABASE_URL 和 JWT_SECRET
npm run dev
```

前端 http://localhost:5173 ，后端 http://localhost:3000 ，/api 已配置代理。

## 二、生产部署（Docker，推荐）

```bash
scp -r shanji-v2.0-source user@your-server:/opt/shanji
cd /opt/shanji
# 修改 docker-compose.yml：POSTGRES_PASSWORD、DATABASE_URL 里的密码、JWT_SECRET
docker compose up -d --build
docker compose ps
```

访问 http://服务器IP:3000 即可。首次启动会自动创建 4 个管理员账号（bcrypt 加密存储）。

## 三、绑定域名与 HTTPS

用 Caddy 最简单，自动申请证书：

```
your-domain.com {
    reverse_proxy app:3000
}
```

也可以在前面挂 Nginx + certbot。

## 四、默认账号

| 角色 | 用户名 | 密码 |
|---|---|---|
| 超级管理员 | smsj7891 | smsj7891knb |
| 中级管理员 | cynb12345 | cy6767nb |
| 普通管理员 | xiaoxin123 | xiaoxinznb1 |
| 普通管理员 | shenjin666 | shenjin12345 |

**上线前务必修改密码。**

## 五、数据备份

```bash
docker exec shanji-db pg_dump -U shanji shanji > backup_$(date +%F).sql
cat backup_xxx.sql | docker exec -i shanji-db psql -U shanji -d shanji
```

## 六、常见问题

- 启动报 DATABASE_URL 缺失：检查 docker-compose.yml 的 environment
- 页面 404：确认 npm run build 后 dist/client/index.html 存在
- 接口 404：反代要转发到 3000，不要把 /api 当静态文件
- 登录后掉线：JWT_SECRET 重启前后不一致，固定该值
- 方糖推不出去：服务器需能访问 sctapi.ftqq.com
