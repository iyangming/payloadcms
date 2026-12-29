# Payload Monorepo 项目总览

> 本文档面向新加入的开发者与 AI 助手，覆盖项目定位、整体架构、技术栈、本地启动与开发指南。
> 权威细节以仓库内 `AGENTS.md`、`CONTRIBUTING.md`、`docs/` 为准。

## 1. 项目定位

这是 [Payload CMS](https://payloadcms.com) 的官方 Monorepo（当前版本 `4.0.0-beta.15`）。

Payload 是一个 **Next.js 原生的开源 Headless CMS / 应用框架**：

- 直接安装在宿主 Next.js 应用的 `/app` 目录中（也支持 TanStack Start 适配器）。
- 同时提供后台管理面板（React）、REST API、GraphQL API、Local API（服务端直接调用）和访问控制体系。
- 全 TypeScript，配置即 Schema，可通过 CLI 自动生成类型、导入映射（importMap）、数据库迁移等。
- 通过插件、存储适配器、数据库适配器、富文本适配器等模块化扩展。

## 2. 技术栈

| 维度 | 技术选型 |
| --- | --- |
| 运行时 | Node.js `24.22.3`（engines: `^24.22.3 \|\| >=26.13.1`） |
| 包管理 | pnpm `11.28.6`（**必须使用 pnpm**，yarn/npm 不可用），isolated node linker |
| 构建编排 | Turborepo（`turbo.json`，按依赖拓扑构建 `dist/`） |
| 前端框架 | React `19.3.x`、Next.js `16.5.0`（App Router、React Server Components、Turbopack） |
| 备选框架适配 | `@payloadcms/tanstack-start`（`app-tanstack`） |
| 语言 | TypeScript 6（`typescript` 由 catalog 固定）+ TS7 原生检查（`@typescript/native`） |
| 数据库 / ORM | MongoDB（Mongoose 9）、PostgreSQL / SQLite / D1（Drizzle ORM + drizzle-kit）、Vercel Postgres |
| 富文本 | Lexical（`@payloadcms/richtext-lexical`） |
| API 层 | REST、GraphQL（graphql 16 / graphql-http）、Local API、SDK（`@payloadcms/sdk`） |
| 校验 | Zod 4 |
| 样式 | 原生 CSS（不再新增 SCSS）+ CSS 变量设计令牌（`packages/ui/src/css/`），Stylelint 约束 |
| Lint / Format | oxlint（含自定义 `oxlint-plugin` 与 `oxlint-config`）+ oxfmt + Stylelint |
| 测试 | Vitest（int / components / unit / rsc / eval 多 project）、Playwright（e2e 与 visual regression）、tstyche（类型测试） |
| 图片处理 | Sharp（`@payloadcms/transformer-sharp`，请求时缩放/裁剪） |
| 支付 / 邮件 / 存储 | Stripe、Nodemailer / Resend、S3 / GCS / Azure / R2 / Vercel Blob |
| 国际化 | 自研 i18n 字典（`packages/translations` + 各包 `i18n`），支持多语言后台 |

## 3. 仓库结构

```text
payload/
├── app/                      # 根级 Next.js 测试/开发宿主应用（(payload) 路由挂载 Admin/API/(app) 示例）
├── app-tanstack/             # TanStack Start 宿主应用（验证 tanstack-start 适配器）
├── packages/                 # 所有可发布 npm 包（workspace）
│   ├── payload/              # 核心：配置、collections、fields、auth、database、hooks、local API、CLI、校验
│   ├── next/                 # Next.js 适配器：路由、RSC、withPayload、admin/api 页面与 route handler
│   ├── tanstack-start/       # TanStack Start 适配器
│   ├── ui/                   # Admin 面板 React 组件库与设计令牌 CSS
│   ├── richtext-lexical/     # Lexical 富文本编辑器及特性
│   ├── drizzle/              # 各 SQL 适配器共享的 Drizzle 底层工具
│   ├── db-mongodb / db-postgres / db-sqlite / db-d1-sqlite / db-vercel-postgres
│   ├── storage-*             # 文件存储适配器（s3/r2/gcs/azure/vercel-blob）
│   ├── email-* / kv-redis / graphql / sdk
│   ├── plugin-*              # 官方插件（seo、form-builder、ecommerce、search、redirects、nested-docs、
│   │                         #   multi-tenant、sentry、stripe、import-export、mcp、cloud-storage、payload-cloud）
│   ├── live-preview*         # Live Preview SDK（core / react / vue）
│   ├── translations/         # 多语言词条
│   ├── admin-bar/ codemod/ create-payload-app/ transformer-sharp/
│   ├── oxlint-config / oxlint-plugin / typescript-plugin
├── test/                     # 集成/E2E 测试套件（每个子目录是一个独立 Payload 配置 + 测试）
│   ├── _community/           # `pnpm dev` 默认使用的示例套件
│   ├── __helpers/            # int / e2e / components / shared 测试工具
│   ├── __setup/              # 各框架的 dev/prod 服务器启动器
│   ├── dev.ts runInit.ts ... # 测试与开发编排脚本
│   └── <feature>/            # config.ts + int.spec.ts + e2e.spec.ts + payload-types.ts
├── templates/                # 官方模板（blank、website、ecommerce、with-postgres 等）
├── examples/                 # 独立示例项目（astro、remix、custom-server 等）
├── tools/                    # 内部工具（releaser、scripts、codemod/upgrade 等）
├── docs/                     # MDX 文档站内容源（随代码维护）
├── scripts/                  # 仓库脚本（clean、docker、pack 等）
├── AGENTS.md                 # AI 助手与协作者规则
├── CONTRIBUTING.md           # 贡献指南
└── pnpm-workspace.yaml       # workspace + catalog 依赖版本统一
```

### 核心包关系（简化）

```text
payload (核心运行时/配置/字段/API)
  ├── @payloadcms/richtext-lexical  ── 编辑器适配
  ├── @payloadcms/drizzle ── db-postgres / db-sqlite / db-d1-sqlite
  ├── @payloadcms/db-mongodb
  ├── @payloadcms/next / @payloadcms/tanstack-start ── 框架适配（路由、RSC）
  │        └── @payloadcms/ui ── Admin 面板组件
  ├── plugin-* / storage-* / email-* ── 扩展能力
  └── @payloadcms/translations ── 词条
```

`packages/payload` 在开发态通过 `exports` 直接指向 `src/`（`main: ./src/index.ts`），发布态通过 `publishConfig` 指向 `dist/`。`test/` 依赖工作区源码与运行时注入（SWC/tsx）。

## 4. 本地启动

### 4.1 环境准备

1. Node.js `24.22.3`（可用 mise，见 `.tool-versions`）。
2. 安装 pnpm `11.28.6`（`npm add -g pnpm` 或 `corepack`）。
3. 复制环境变量：
   ```bash
   cp .env.example .env
   ```
   编辑 `PAYLOAD_DATABASE`（默认 `mongodb`；本地不想起 Docker 可用 `sqlite`）。
4. 安装依赖（根目录执行一次）：
   ```bash
   pnpm install
   ```
   `prepare` 钩子会安装 husky 并构建 `@payloadcms/typescript-plugin`。

### 4.2 启动数据库

```bash
pnpm docker:start   # 清理并启动 PostgreSQL / MongoDB / 存储模拟器（全新数据）
pnpm docker:clean   # 停止并移除全部服务
pnpm docker:test    # 测试数据库连接
```

服务定义在 `test/docker-compose.yml`，使用 profiles（`postgres`、`mongodb`、`mongodb-atlas`、`storage`、`all`）。

| 数据库 | 连接地址 |
| --- | --- |
| PostgreSQL | `postgres://payload:payload@127.0.0.1:5433/payload` |
| MongoDB | `mongodb://payload:payload@localhost:27018/payload?authSource=admin&directConnection=true&replicaSet=rs0` |
| MongoDB Atlas Local | `mongodb://localhost:27019/payload?directConnection=true&replicaSet=mongodb-atlas-local` |

SQLite 无需 Docker（使用本地文件）。

`PAYLOAD_DATABASE` 可选值：`mongodb`、`mongodb-atlas`、`cosmosdb`、`documentdb`、`firestore`、`postgres`、`postgres-custom-schema`、`postgres-uuid`、`postgres-uuidv7`、`postgres-read-replica`、`sqlite`、`sqlite-uuid`、`sqlite-uuidv7`、`supabase`、`d1`、`vercel-postgres` 等。

### 4.3 启动开发服务器

```bash
pnpm dev <test-suite>          # 默认 _community；Next.js + Turbopack，自动寻找可用端口（默认 3000）
pnpm dev fields                # 以 test/fields 配置启动
PAYLOAD_DATABASE=sqlite pnpm dev   # 通过环境变量切换数据库（也可写入 .env）
pnpm dev:postgres <suite>      # PostgreSQL（另有 dev:vercel-postgres）
pnpm dev <suite> -o            # 启动后自动打开 admin
pnpm dev <suite> --no-auto-login   # 关闭自动登录
pnpm devsafe                   # 删除 .next 后重启
pnpm dev:tanstack <suite>      # 使用 TanStack Start 适配器
pnpm dev:prod <suite>          # 以生产构建（打包后的 dist）运行
```

启动流程（`test/dev.ts`）：

1. 读取 `.env`，解析套件参数并选择框架（`next` 或 `tanstack-start`）。
2. 检查数据库可达性，执行该套件的 `beforeTest` 钩子。
3. `runInit` 初始化 Payload 配置、执行建表/迁移。
4. 启动 Next dev server（`app/(payload)` 路由由 Payload 适配器接管），默认自动登录：
   - 邮箱 `dev@payloadcms.com`，密码 `test`。
5. 调用 `/api/re-initialize` 写入种子数据（`--seed false` 可关闭）。

### 4.4 常用 CLI

```bash
pnpm payload <dir> <command>         # 针对 test/<dir>/config.ts 运行 Payload CLI
pnpm dev:generate-types <dir>        # 生成 payload-types.ts（改测试配置后必须重新生成并提交）
pnpm dev:generate-importmap <dir>    # 生成 admin importMap
pnpm dev:generate-db-schema <dir>    # 生成数据库 schema
pnpm dev:generate-graphql-schema <dir>
```

### 4.5 Devcontainer

仓库提供 `.devcontainer`，支持 VS Code "Reopen in Container" 或 `devcontainer up` + `devcontainer exec zsh`。
容器内默认 `PAYLOAD_DATABASE=sqlite`，因此 `pnpm docker:start` 仅在切换到 mongodb/postgres 时需要。

## 5. 开发指南

### 5.1 代码约定（摘要，详见 `AGENTS.md`）

- **对象参数**：公共函数用对象参数 `fn({ name })`，避免位置参数，保证向后兼容。
- **避免类型强转**：不使用 `as any` / `as unknown as X`；应修复类型，确有必要需注释说明。
- **先搜索已有工具与类型**再新写。
- **独立 `import type` 语句**（即便同一模块）。
- **标签渲染**用 `@payloadcms/translations` 的 `getTranslation`，不要自行判断 label 类型。
- **Input 组件可脱离 Payload Form 使用**：Form 状态、form UUID、editDepth 由 Field 通过 props 下发（参考 `CheckboxField` / `CheckboxInput`）。
- **禁止硬编码用户可见文案**：英文 key 优先加入 `packages/translations/src/languages/`，插件放自身 `src/translations/`，lexical 特性放 `i18n.ts`；其余语言可用 `translateNewKeys` 脚本或留待维护者翻译。
- **URL 构造**：admin/API 地址使用 `payload/shared` 的 `formatAdminURL`，query string 使用 `qs-esm`，不要手拼。
- **服务端权限**：服务端函数/视图/端点保持 `overrideAccess: false`（默认）并传入 `user`，不要以用户身份绕过访问控制。
- **显式命名再导出**：禁止 `export *`（会破坏生产环境 client/server boundary）。
- **服务端组件引用客户端组件**：必须从 `exports/client/index.js` 导入（必要时在该行禁用 `payload/no-imports-from-exports-dir`），不能走相对路径；`pnpm dev` 无法发现此问题，需用 `pnpm prepare-run-test-against-prod` + `pnpm dev:prod <dir>` 验证。
- **UI 变更**需关注可访问性（渲染、交互、焦点、键盘、内容、语义）。
- **行为变化**同步更新 `docs/` 下相关示例。
- **测试**：优先集成/E2E；回归测试必须"撤回修复会失败"；优先加入已有套件/配置；集成测试从 `test/__helpers/int/vitest.ts` 导入 `test` 并使用 `test.suite(name, { config: './config.ts' }, ...)`；新套件使用默认逐测试重置，不要自行初始化/重置 Payload。
- **示例可用性**：需要时用 `memoize` 稳定传给自定义 hook 的数组/对象引用。

### 5.2 CSS 约定

- 新样式一律写**原生 CSS**，不新增 SCSS。
- 仅在 `packages/ui/src/` 与 `templates/` 运行 Stylelint；其他目录需手动遵守：仅 `min-width` 媒体查询、断点限定 `400/768/1024/1440px`、无 `!important`、无亚像素值、通用选择器之上不用 `:has()`。
- 使用**逻辑属性**（`margin-inline-start`、`inset-inline` 等），保证 RTL。
- 使用设计令牌（`--spacer-*`、语义 `--color-*`、`--radius-*`、`--stroke-width-*`、`--elevation-*`、`--text-*`），不用裸值；`--ramp-*` 仅限 `colors.css`。
- 共享 CSS 也会运行在 Shadow DOM：令牌默认值需同时定义在 `:root` 与 `:host`（媒体查询内同样），主题/增强对比选择器补充 `:host(...)` 等价写法且不提高文档优先级，文档级 reset 与后台布局不要放进 `:host`。
- 修改共享令牌/主题后，需在文档与加载该样式表的 shadow root 中验证受影响状态。

### 5.3 构建

```bash
pnpm build                 # 核心包构建（排除 plugin/storage/templates）
pnpm build:all             # 全量构建（排除 templates）
pnpm build:core:force      # 清理后强制重建（等价 build:force）
pnpm build:ui              # 单包构建示例（支持 build:<pkg> 快捷脚本）
pnpm clean:build           # 清理 dist/.next/.turbo/tsbuildinfo
pnpm reinstall             # clean:all + pnpm install
```

Turborepo 按 `^build` 依赖拓扑构建，产物为各包 `dist/`。

### 5.4 测试

```bash
pnpm test                  # 全量：int + components + e2e
pnpm test:int              # 集成测试（默认 MongoDB；支持 <dir> 过滤，但 fields 会同时跑 fields-relationship）
pnpm test:int:postgres     # 切换到 PostgreSQL（另有 test:int:sqlite、test:int:firestore）
pnpm test:e2e <dir>        # Playwright E2E
pnpm test:components       # 组件测试（Vitest browser）
pnpm test:unit             # unit + rsc
pnpm test:types            # tstyche 类型测试
pnpm test:visual           # 视觉回归（Docker 固定镜像）
pnpm test:visual:update    # 更新视觉基线（仅此方式允许生成基线）
pnpm test:a11y             # 可访问性测试
```

- 测试目录结构：
  ```text
  test/<suite>/
    config.ts            # 轻量化 Payload 配置，建议复用 buildConfigWithDefaults
    int.spec.ts          # Vitest 集成测试
    e2e.spec.ts          # Playwright E2E
    payload-types.ts     # 生成类型（pnpm dev:generate-types <suite>）
  ```
- 数据库专项测试：`test.options(name, { db: 'drizzle' }, fn)`。
- E2E 默认启用 Next.js `cacheComponents`；行为依赖该模式的测试需标注 `@also-without-cache-components`（可用 `PAYLOAD_DISABLE_CACHE_COMPONENTS=true` 关闭）。
- 测试产物/文件/环境改动需自行清理。
- 视觉基线**只能**通过 `pnpm test:visual:update` 在固定 Docker 镜像中生成，禁止本机截取或手工提交。

### 5.5 代码检查与格式化

```bash
pnpm lint            # oxlint packages tools
pnpm lint:fix        # 自动修复（含 test）
pnpm lint:css        # Stylelint
pnpm format          # oxfmt 格式化
pnpm format:check    # 仅检查
```

提交时由 `lint-staged` 对暂存文件执行修复。

### 5.6 数据库迁移与类型

- SQL 适配器使用 Drizzle 迁移；schema 变更后运行 `pnpm dev:generate-db-schema <dir>` 生成迁移文件。
- 变更测试配置后务必执行 `pnpm dev:generate-types <dir>`，并将重新生成的 `payload-types.ts` 一并提交。

### 5.7 国际化 (i18n)

1. 在对应包的英文词条中新增 key（core 在 `packages/translations/src/languages/en.ts` 等；lexical 在对应特性 `i18n.ts`；插件在插件 `src/translations/`）。
2. 组件中使用 `const { t } = useTranslation()` 后 `t('yourKey')`。
3. 翻译其他语言：在 `.env` 中配置 `OPENAI_KEY` 后运行 `pnpm translateNewKeys`（或对应包内脚本）；外部贡献者可跳过。

### 5.8 提交与 PR 规范

- 仅当被要求时才 push 或开 PR，默认开 Draft。
- PR 标题格式 `<type>(<scope>): <小写标题>`，type 取自 `.github/workflows/pr-title.yml`（如 `feat`、`fix`、`docs`、`test`、`refactor`、`chore`），scope 通常为包名（`payload` 核心包可省略；templates/examples 用 `chore(templates)` / `chore(examples)`）。
- 合并采用 squash，PR 标题即提交信息；首个提交与标题一致，后续提交用 `chore`。
- 修复需双 PR：一个面向 `main`（v4），一个面向 `3.x`（v3），互相链接；功能仅进 `main`。
- 避免破坏性变更（除非符合 `docs/migration-guide/versioning.mdx` 例外）；破坏性 PR 标题加 `!` 并附 `## Breaking Changes`（说明影响人群、迁移步骤，用户代码改动给 `diff` 块）。
- 互相依赖的 PR 使用 GitHub 原生 stacked PR（`gh stack` 扩展）。
- 交互或行为变更（含 bug 修复）需用 `record-pr-demo` skill 记录，有 before 时提供前后对比；纯静态视觉变更用截图。
- PR 描述保持简短随性，并加一行 "Written with AI"。

## 6. 架构要点速览

- **配置驱动**：`payload.config` 定义 collections、globals、fields、admin、db、editor、plugins、hooks、access、i18n、typescript 等；`sanitizeConfig` 归一化后驱动所有运行时行为。
- **请求路径**：Next.js App Router 中 `app/(payload)/admin/[[...segments]]` 渲染 Admin，`app/(payload)/api/[...slug]` 处理 REST，`/api/graphql` 处理 GraphQL；`packages/next` 提供 route handler 与 `withPayload` 封装。
- **Local API**：服务端直接调用 `payload.create/find/update/delete` 等，与 REST/GraphQL 共享同一套操作层与 hooks/access 校验。
- **字段系统**：`packages/payload/src/fields` 定义字段类型、校验、序列化、前端组件映射；Lexical 富文本在此基础上扩展节点与特性。
- **数据库层**：`packages/payload/src/database` 抽象适配器接口，Mongo 走 Mongoose，SQL 走 `@payloadcms/drizzle`（含版本、批量、事务、迁移）。
- **Admin UI**：`@payloadcms/next` 路由 + `@payloadcms/ui` 组件 + 每套配置生成的 importMap（自定义组件映射）。
- **类型生成**：`dev:generate-types` 读取配置生成强类型 `payload-types.ts`，配合 TypeScript 插件做组件导入路径校验。

## 7. 常见问题

- **`pnpm dev` 报端口占用**：脚本会自动递增端口，无需处理。
- **数据库连接失败**：确认已 `pnpm docker:start`，或 `.env` 中 `PAYLOAD_DATABASE` 与本地数据库匹配；用 `pnpm docker:test` 验证。
- **改了测试配置但类型报错**：重新执行 `pnpm dev:generate-types <suite>`。
- **Admin 自定义组件空白 / 生产行为异常**：检查是否从 `exports/client/index.js` 导入客户端组件、importMap 是否已生成。
- **Windows 建议**：优先使用 Git Bash / PowerShell 7，路径不要含空格；`test:visual` 依赖 Docker。

## 8. 延伸阅读

- `AGENTS.md`：AI 助手与开发者协作规则（命令、代码、CSS、测试、PR）。
- `CONTRIBUTING.md`：贡献指南、数据库配置、测试与文档预览。
- `docs/`：官方文档源（MDX），按主题分目录。
- `docs/migration-guide/`：版本迁移与破坏性变更规范。
