# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

RuoYi-Vue-Plus 前端项目，基于 [vben5 & antdv-next](https://github.com/vbenjs/vue-vben-admin) 构建。这是一个 monorepo 结构，使用 pnpm workspaces + turbo 管理。

**Node.js**: >=22.16.0 (required for oxc formatter plugin)
**Package Manager**: pnpm only

## Monorepo Structure

```
apps/
  web-antd/           # Main antdv-next application (主开发路径)

packages/
  @core/
    base/             # 基础能力 (composables, preferences)
    ui-kit/           # 底层 UI 组件库
    preferences/      # 用户偏好设置
  effects/
    common-ui/        # 通用 UI 组件 (authentication, dashboard, profile, fallback)
    hooks/            # 组合式函数
    layouts/          # 布局组件 (basic, authentication, iframe, widgets)
    plugins/          # 插件
    request/          # HTTP 请求客户端 (基于 axios/alova)
  constants/          # 常量定义
  icons/              # 图标
  locales/            # 国际化
  preferences/        # 应用偏好设置
  stores/             # Pinia 状态管理 (user, tabbar, timezone, access)
  styles/             # 全局样式
  types/              # TypeScript 类型
  utils/              # 工具函数

internal/
  lint-configs/       # ESLint/Stylelint 配置
  vite-config/        # Vite 配置封装
  tailwind-config/    # Tailwind CSS 配置
  tsconfig/           # TypeScript 配置
```

## Key Commands

```bash
# 开发
pnpm dev:antd                    # 启动 antdv-next 开发服务器

# 构建
pnpm build:antd                   # 生产环境打包
pnpm build:antd:test             # 测试环境打包
pnpm build                        # 构建所有包

# 代码质量
pnpm lint                         # 运行 ESLint + Stylelint
pnpm format                       # 格式化代码 (oxfmt)
pnpm check                        # 类型检查 + 循环依赖 + 拼写检查
pnpm check:type                   # TypeScript 类型检查
pnpm test:unit                    # 运行单元测试 (vitest)
pnpm test:e2e                     # E2E 测试

# 其他
pnpm commit                       # 交互式提交 (czg)
pnpm changeset                    # 管理版本变更
```

## Architecture

### Request Layer (`packages/effects/request`)
- 基于 axios 的 HTTP 客户端
- API 模块按业务划分: `system/`, `monitor/`, `tool/`, `workflow/`
- 请求/响应加密使用 RSA

### State Management (`packages/stores`)
- 使用 Pinia 作为状态管理
- 主要 Store: `useUserStore` (用户信息), `useTabbarStore` (标签页), `useTimezoneStore` (时区)
- 使用 `pinia-plugin-persistedstate` 持久化

### Routing (`apps/web-antd/src/router`)
- 使用 `mergeRouteModules` 合并动态路由模块
- 路由文件位于 `router/routes/modules/`
- 路由守卫: `access.ts` (权限控制), `guard.ts` (导航守卫)

### UI Components
- 布局系统: `packages/effects/layouts/src/basic/` (基础布局), `authentication/` (认证布局)
- 通用组件: `packages/effects/common-ui/src/ui/` (authentication, dashboard, fallback, profile)
- 底层 UI: `packages/@core/ui-kit/`

### 环境配置
- `.env.development` - 开发环境
- `.env.production` - 生产环境
- `.env.test` - 测试环境
- Vite 代理配置在 `apps/web-antd/vite.config.ts`

## Git Commit Convention

使用 Angular 规范:
- `feat` - 新功能
- `fix` - 修复 bug
- `refactor` - 重构
- `docs` - 文档
- `chore` - 依赖/脚手架
- `types` - 类型定义
