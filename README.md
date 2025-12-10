## 项目简介

这是一个基于 **Next.js** 和 **Cloudflare Workers（@opennextjs/cloudflare）** 的前端应用示例。  
本仓库中的所有名称、地址、账号等均为示例占位信息，不代表任何真实项目或个人/企业。

目标：**克隆代码后，按照本 README 步骤配置参数，即可在本地和 Cloudflare 上跑起来。**

---

## 技术栈

- **框架**: Next.js 15（App Router）
- **运行时**: Cloudflare Workers（通过 `@opennextjs/cloudflare` 适配）
- **语言**: TypeScript / JavaScript
- **依赖管理**: npm
- **数据库（示例）**: Cloudflare D1
- **邮件发送**: SMTP（如企业邮箱、第三方邮件服务）

---

## 环境要求

- **Node.js**: 建议使用当前 LTS 版本（例如 20.x），最低 18+  
- **npm**: 自带于 Node.js，也可使用 `pnpm` / `yarn`（需自行修改命令）  
- **Cloudflare 账号**（用于部署）  
- 本地已安装 **Wrangler CLI**：

```bash
npm install -g wrangler
```

---

## 安装依赖

在项目根目录执行：

```bash
npm install
```

---

## 配置说明（重要）

本项目将 **真实配置文件全部加入 .gitignore**，仓库中只保留示例文件。  
你需要根据示例文件创建本地配置，并填入自己的参数。

### 1. 本地开发环境变量（`.dev.vars`）

1. 复制示例文件：

   ```bash
   cp .dev.vars.example .dev.vars
   ```

2. 打开 `.dev.vars`，根据实际情况修改：

   - `APP_NAME`：应用名称（任意字符串）
   - `SMTP_HOST`：SMTP 服务器地址（例如 `smtp.example.com`）
   - `SMTP_PORT`：端口（例如 `465`）
   - `SMTP_USER`：登录账号（例如 `noreply@example.com`）
   - `SMTP_PASS`：SMTP 密码或授权码
   - `SMTP_ENCRYPTION`：加密方式（例如 `ssl` / `tls`）
   - `SMTP_FROM`：发件人地址（例如 `noreply@example.com`）

> `.dev.vars` 仅在本地使用，已被 `.gitignore` 忽略，不会提交到仓库。

### 2. Cloudflare Wrangler 配置（`wrangler.jsonc` / `wrangler.toml`）

项目提供了两个示例文件，你可以根据习惯选择其一：

- `wrangler.example.jsonc`
- `wrangler.example.toml`

#### 推荐：基于 `wrangler.example.jsonc`

1. 复制示例文件：

   ```bash
   cp wrangler.example.jsonc wrangler.jsonc
   ```

2. 在 `wrangler.jsonc` 中替换占位符：

   - `"name"`：Workers 名称（例如 `"your-next-app"`）
   - `d1_databases[0].binding`：D1 绑定名（需要与代码中的绑定名称保持一致，例如 `"YOUR_D1_BINDING"`）
   - `d1_databases[0].database_name`：Cloudflare D1 数据库名称
   - `d1_databases[0].database_id`：Cloudflare D1 数据库 ID（在 Cloudflare 控制台可以查看）
   - `vars` 中的 `APP_NAME`、`SMTP_*`：与 `.dev.vars` 中相同的含义，但用于线上环境

> `wrangler.jsonc` 已被 `.gitignore` 忽略，不会提交到仓库。

#### 备选：基于 `wrangler.example.toml`

1. 复制示例文件：

   ```bash
   cp wrangler.example.toml wrangler.toml
   ```

2. 按注释填写 D1 与 SMTP 等配置，含义与上面 JSONC 版本相同。

---

## 本地运行方式

### 方式一：纯 Next.js 开发模式（推荐用来调试 UI / 基本逻辑）

```bash
npm run dev
```

默认访问：`http://localhost:3000`  
你可以从 `app/page.tsx` 或其他页面组件开始开发，保存后会自动热更新。

> 注意：此模式在 Node.js 环境下运行，部分依赖 Cloudflare 绑定的能力（如 D1、KV 等）可能不可用，视代码实现而定。

### 方式二：Cloudflare Workers 预览（接近线上环境）

使用 `@opennextjs/cloudflare` 提供的脚本，在本地模拟 Cloudflare 运行时：

```bash
# 构建并在 Cloudflare 运行时本地预览
npm run preview
```

运行过程中会调用 `wrangler`，请确保已正确登录 Cloudflare 账号并完成上文配置。

> 你也可以先单独构建：
>
> ```bash
> npm run build
> ```

---

## 部署到 Cloudflare Workers

在确保 `wrangler.jsonc`（或 `wrangler.toml`）配置正确后，可以使用以下脚本：

```bash
# 直接构建并部署到 Cloudflare Workers
npm run deploy

# 或仅上传构建产物，不立即部署（视 @opennextjs/cloudflare 版本和配置而定）
npm run upload
```

部署成功后，可以在 Cloudflare 控制台中看到对应的 Workers、D1 数据库等资源。

---

## 常用脚本一览

来自 `package.json`：

- `npm run dev`：Next.js 开发模式（本地 Node.js 运行）
- `npm run build`：构建 Next.js 应用
- `npm run start`：使用 `next start` 启动构建后的本地服务（自托管场景）
- `npm run lint`：代码检查
- `npm run preview`：使用 `@opennextjs/cloudflare` 在本地预览 Cloudflare 运行时
- `npm run deploy`：构建并部署到 Cloudflare
- `npm run upload`：构建并上传到 Cloudflare（不一定立即部署，视配置而定）
- `npm run cf-typegen`：根据 `CloudflareEnv` 接口生成类型定义（供 TypeScript 使用）

---

## 代码规范与原则（示例）

- **SOLID / DRY / SRP**：尽量保持代码职责单一、可复用、易扩展  
- **高内聚、低耦合**：业务逻辑与 UI 层解耦，核心逻辑独立于具体框架实现  
- **统一风格**：建议结合 ESLint / Prettier 等工具统一代码风格

---

## 安全与隐私说明

- 仓库中仅包含 **示例配置文件**（`*.example`），不包含任何真实账号、密码或私钥。  
- 真实配置文件（`.dev.vars`、`wrangler.jsonc`、`wrangler.toml`、`.env*` 等）均已通过 `.gitignore` 排除。  
- 请不要在示例文件中填写真实敏感信息后提交到仓库。

