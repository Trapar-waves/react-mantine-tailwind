<p align="center">
  <img src="../assets/readme/logo.svg" width="56" height="56" alt="Trapar Waves">
</p>

# @trapar-waves/react-mantine-tailwind

![npm version](https://img.shields.io/npm/v/@trapar-waves/react-mantine-tailwind)
![npm dm](https://img.shields.io/npm/dm/@trapar-waves/react-mantine-tailwind)
![License](https://img.shields.io/github/license/Trapar-waves/react-mantine-tailwind)
![GitHub last commit](https://img.shields.io/github/last-commit/Trapar-waves/react-mantine-tailwind)
![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/Trapar-waves/react-mantine-tailwind/release.yml)
![Renovate](https://img.shields.io/badge/renovate-enabled-blue)

[English](../README.md) | [日本語](./README-JP.md) | [Русский язык](./README-RU.md)

> Mantine 组件与 Tailwind CSS 工具类并用的 React 模板。

![React Mantine Tailwind](../assets/readme/hero.svg)

![React Mantine Tailwind 预览](../assets/readme/preview.jpeg)

## 🚀 在线演示

[trapar-waves.github.io/react-mantine-tailwind](https://trapar-waves.github.io/react-mantine-tailwind/)

![Features](../assets/readme/headers/features.svg)

- **现代 UI 框架：** 使用 React (v19) 构建，支持组件驱动的声明式接口。
- **丰富组件库：** 集成 Mantine UI（`@mantine/core` 和 `@mantine/hooks`），提供预构建 UI 元素和实用钩子。
- **实用优先样式：** 采用 Tailwind CSS 配合 `@tailwindcss/postcss`，实现灵活快速的样式开发，同时保持一致性。
- **PostCSS 集成：** 利用 PostCSS 插件如 `postcss-import`、`autoprefixer` 和 `postcss-simple-vars` 进行高级 CSS 处理。
- **类型安全：** 使用 TypeScript (v5.9.x) 增强代码可靠性，并在开发过程中提供强大的类型检查。
- **快速开发工作流：** 使用 Rsbuild（`@rsbuild/core` 和 `@rsbuild/plugin-react`）实现优化构建和高效开发服务器性能。
- **图标支持：** 包含 `@iconify/json` 和 `@iconify/tailwind`，提供可扩展和可定制的图标库。
- **一致的设计语言：** 结合 `postcss-preset-mantine` 和 `tailwind-preset-mantine`，实现 Mantine 和 Tailwind 样式的无缝集成。
- **代码质量：** 包含 ESLint 和 `@antfu/eslint-config`，用于代码检查和最佳实践执行。
- **Git Hooks：** 集成 Husky 和 `lint-staged`，在提交时自动进行代码质量检查。
- **自动化发布：** 利用 GitHub Actions 进行自动化发布和变更日志生成。

![Tech Stack](../assets/readme/headers/tech-stack.svg)

- **框架/库：** React (v19)
- **UI 工具包/样式：** Mantine UI（`@mantine/core`）、Tailwind CSS（`tailwindcss`）
- **构建工具：** Rsbuild（`@rsbuild/core`）
- **语言：** TypeScript (v5.9.x)
- **CSS 处理：** PostCSS 及插件如 `autoprefixer` 和 `postcss-simple-vars`
- **代码检查：** ESLint 和 `@antfu/eslint-config`
- **状态管理：** Zustand
- **路由：** Tanstack Router
- **数据获取：** Tanstack Query (React Query)
- **表格组件：** Tanstack Table

查看 [package.json](../package.json) 获取完整的依赖列表。

![Getting Started](../assets/readme/headers/getting-started.svg)

### 前置条件

- Node.js >= 24
- pnpm、npm 或 bun

### 安装

```bash
pnpm create trapar-waves
```

其他包管理器：

```bash
npm create trapar-waves
pnpm dlx create-trapar-waves
bunx create-trapar-waves
```

然后在模板列表中选择 `react-mantine-tailwind`，执行 `pnpm install` 安装依赖，再用 `pnpm dev` 启动。

![Project Structure](../assets/readme/headers/project-structure.svg)

```
├── public/            # 静态资源
├── src/               # 源代码
│   ├── app.tsx        # 主应用组件
│   ├── globals.css    # 全局样式和 Tailwind 导入
│   ├── index.tsx      # 入口点
│   ├── iconify.ts     # Iconify 配置
│   └── env.d.ts       # 环境类型声明
├── rsbuild.config.ts  # Rsbuild 配置
├── tsconfig.json      # TypeScript 配置
├── eslint.config.js   # ESLint 配置
└── package.json       # 项目依赖和脚本
```

## 🧹 使用清单

- [ ] 修改 `package.json` 的 `name` 与 `description`
- [ ] 替换页面标题与 favicon
- [ ] 修改 `LICENSE` 中的版权持有人
- [ ] 删除 `release.yml`（会发布到 npm）与不需要的 `pages.yml`
- [ ] 部署到子路径时设置 `BASE_PATH`
- [ ] 清掉示例数据

## 🧭 选哪个

| 模板 | 适用场景 |
|---|---|
| React Tailwind | 需要最小的 React + Tailwind 基座 |
| React Mantine Tailwind | 需要现成的 Mantine 组件与 Tailwind 工具类 |
| React TanStack | 需要类型安全路由与服务端状态缓存 |
| React Ant Design Pro | 需要企业级中后台骨架 |
| React Three MapLibre | 需要基于 MapLibre 的 3D 地图 |
| React VisGL MapLibre | 需要 Deck.gl 大规模地理可视化 |
| Vue Tailwind | 需要最小的 Vue 3 基座 |
| CLI Template | 需要带打包与彩色日志的 Node CLI |
| LLM Template | 需要带测试的类型化 AI 应用 |

![Contributing](../assets/readme/headers/contributing.svg)

欢迎贡献，非常感谢！请按照以下步骤贡献：

1. Fork 仓库
2. 创建特性分支（`git checkout -b feature/amazing-feature`）
3. 提交更改（`git commit -m 'Add some amazing feature'`）
4. 推送到分支（`git push origin feature/amazing-feature`）
5. 创建 Pull Request

![License](../assets/readme/headers/license.svg)

MIT License © 2025 Trapar Waves

## 👤 作者

- **Rikka：** [admin@rikka.cc](mailto:admin@rikka.cc)
- **GitHub 主页：** [Muromi-Rikka](https://github.com/Muromi-Rikka)

## 🔗 链接

- **仓库：** https://github.com/Trapar-waves/react-mantine-tailwind
- **Issues：** https://github.com/Trapar-waves/react-mantine-tailwind/issues
- **官网：** https://trapar-waves.github.io/website/
- **文档：** https://trapar-waves.github.io/website/docs/

---

名字取自《交响诗篇》中的 trapar 波——我们只是造一些能乘上它们的模板。
