<div align="center">

# Open Mail

自托管邮箱完整方案：Cloudflare Worker 后端 + Vue 网页端 + Flutter Android App

<p>
  <img src="https://img.shields.io/badge/license-MIT-3DA639?style=flat-square" alt="license" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Vue_3-4FC08D?style=flat-square&logo=vue.js&logoColor=white" alt="Vue 3" />
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare Workers" />
</p>

</div>

---

## 简介

Open Mail 是一套可完全自托管的邮箱系统：后端跑在 Cloudflare Workers 上，网页端用 Vue 3 构建，另提供原生 Flutter Android 客户端。三大模块共用同一套 `/api` 接口，只需一个域名即可创建多个邮箱地址，无需自备服务器即可搭建属于自己的邮件服务。

![预览](docs/preview.png)

## ✨ 功能特性

- **📧 收发邮件**：通过 Resend 或 Cloudflare Email 发送邮件，收件统一存入 D1，支持附件收发。
- **🗂️ 邮箱管理**：一个域名下创建多个邮箱地址，支持收件箱、未读管理、草稿与写信。
- **⭐ 星标与检索**：邮件星标标记、多条件查询与归档。
- **📦 附件存储**：附件基于 Cloudflare R2 对象存储上传、下载与预览。
- **🛡️ 后台管理**：用户、角色与 RBAC 权限、注册码、系统设置等管理能力。
- **📈 数据统计**：基于 ECharts 的可视化面板，查看用户与邮件增长等数据。
- **🔔 邮件推送**：支持转发到 Telegram Bot 或自定义 Webhook。
- **🔐 多种登录**：支持账号密码，以及 LinuxDO / GitHub / Google OAuth 登录。
- **🤖 智能能力**：Workers AI 验证码识别，Turnstile 人机验证防自动注册。
- **🌐 多端多语言**：响应式网页（含 PWA）+ Flutter Android App，内置中英文 i18n。
- **📡 开放接口**：提供批量建用户、按条件查询邮件等 Open API，并带每小时定时清理任务。

## 🧱 技术栈 / 架构

- **后端（mail-worker）**：Cloudflare Workers + [Hono](https://hono.dev/)、[Drizzle ORM](https://orm.drizzle.team/)，数据落 D1，缓存用 KV，附件用 R2，发信走 Resend / Cloudflare Email，AI 用 Workers AI。
- **网页端（mail-vue）**：Vue 3 + Vite、Element Plus、Pinia、Vue Router、ECharts，Vite 构建产物直接输出到 Worker 的静态资源目录。
- **客户端（mail-flutter）**：Flutter（Dart）原生 Android App，复用同一套 `/api`。

整体架构为**单一 Worker**：既提供 `/api` REST 接口，又通过静态资源绑定托管 Vue 构建产物，三端共用同一后端。

## 🚀 快速开始

> 示例配置中的域名、数据库 ID、密钥等均为占位符，部署前请替换为你自己的值。

### 后端（Cloudflare Worker）

```bash
cd mail-worker
pnpm install

# 编辑 wrangler.toml：启用并填写 D1 / KV / R2 绑定，配置 domain、admin、jwt_secret 等变量
# 部署（wrangler.toml 的 [build] 会自动构建 mail-vue 并输出到 mail-worker/dist）
npx wrangler deploy

# 首次部署后初始化数据库（路径中的 secret 需与 jwt_secret 一致，成功返回 success）
curl "https://<你的域名>/api/init/<JWT_SECRET>"
```

### 网页端（Vue）

```bash
cd mail-vue
pnpm install
pnpm dev      # 本地开发，默认请求 http://127.0.0.1:8787/api（见 .env.dev）
pnpm build    # 发布构建，产物输出到 ../mail-worker/dist（见 .env.release）
```

### Android App（Flutter）

```bash
cd mail-flutter
# 将 lib/api.dart 顶部的 kSiteBase 改为你的后端地址
flutter pub get
flutter build apk --debug
```

此外，仓库自带 GitHub Actions：向 `main` 推送 `mail-worker/**` / `mail-vue/**` 时自动部署到 Cloudflare，推送 `mail-flutter/**` 时自动构建 APK。

## 📂 目录结构

```
open-mail/
├── mail-worker/    # Cloudflare Workers 后端（Hono + D1/KV/R2 + Resend/CF 发信）
│   └── src/        # api / service / dao / email / security / i18n 等
├── mail-vue/       # Vue 3 网页端（Element Plus + Pinia + Vite）
│   └── src/        # views / components / router / store / request 等
├── mail-flutter/   # Flutter Android 客户端
│   └── lib/        # screens / api.dart / models.dart 等
├── docs/           # 截图资源（preview.png）
├── doc/            # 演示图 / logo
└── .github/        # CI：Cloudflare 部署 & APK 构建
```

## 📄 许可 / 致谢

- 本项目基于 [MIT License](LICENSE) 开源，版权归原作者 **aslost (c) 2025** 所有。
- 后端与网页端 fork 自上游开源项目，保留原 MIT License 与上游署名。
- 软件按 **“AS IS”** 提供，不附带任何明示或暗示的担保；示例配置均为占位符，部署前请替换为你自己的值。
