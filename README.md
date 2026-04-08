<div align="center">

# 🖼️ Picture Frontend

**现代化的高性能图片管理系统前端界面**

[![Vue](https://img.shields.io/badge/Vue.js-3.x-4FC08D.svg?style=for-the-badge&logo=vue.js)](https://github.com/yuanyu-1016/picture-frontend)
[![Vite](https://img.shields.io/badge/Vite-B73BFE.svg?style=for-the-badge&logo=vite)](https://github.com/yuanyu-1016/picture-frontend)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6.svg?style=for-the-badge&logo=typescript)](https://github.com/yuanyu-1016/picture-frontend)
[![Stars](https://img.shields.io/github/stars/yuanyu-1016/picture-frontend?style=for-the-badge&color=yellow)](https://github.com/yuanyu-1016/picture-frontend/stargazers)
[![Forks](https://img.shields.io/github/forks/yuanyu-1016/picture-frontend?style=for-the-badge&color=orange)](https://github.com/yuanyu-1016/picture-frontend/network/members)
[![Issues](https://img.shields.io/github/issues/yuanyu-1016/picture-frontend?style=for-the-badge&color=red)](https://github.com/yuanyu-1016/picture-frontend/issues)
[![License](https://img.shields.io/github/license/yuanyu-1016/picture-frontend?style=for-the-badge&color=blue)](https://github.com/yuanyu-1016/picture-frontend/blob/main/LICENSE)

[描述](#-描述) • [核心功能](#-核心功能) • [目录结构](#-目录结构) • [安装](#-安装) • [使用](#-使用) • [支持](#-支持) • [贡献](#-贡献) • [作者](#-作者)

</div>

---

## 📝 描述

**Picture Frontend** 是企业级图片管理系统的现代化前端项目。

本项目采用最新的前端技术栈构建，核心基于 **Vue 3** 组合式 API (Composition API) 编写，搭配构建工具 **Vite** 提供极速的冷启动和热更新(HMR)体验。项目中全面引入了 **TypeScript** 强化静态类型检查，确保复杂业务逻辑的健壮性与可维护性。我们致力于为用户提供流畅、直观且响应式的图片资产管理体验。

> **🔗 配套后端项目**
> 本项目的前后端完全分离。本仓库仅包含用户界面层代码，系统的核心数据存储、业务流转及云端 OSS 交互均由基于 DDD 架构的后端服务提供。
> 👉 **[yuanyu-1016/picture-backend-ddd](https://github.com/yuanyu-1016/picture-backend-ddd)**

---

## 🎯 核心特性

- **⚡ 极致的开发与访问速度**：基于 Vite 构建，摆脱传统的 Webpack 打包耗时，毫秒级热更新，显著提升开发效率。
- **🛡️ 类型安全的编程体验**：深度集成 TypeScript，提供完善的接口参数与响应体类型定义，减少运行时错误。
- **🎨 现代化的 UI 交互**：响应式布局设计，完美适配不同尺寸的屏幕，提供丝滑的图片瀑布流展示、上传进度反馈等交互细节。
- **⚙️ 规范的代码工程**：内置 ESLint + Prettier，强制统一代码风格；预设完备的 `tsconfig` 与环境变量配置。

---

## 📂 目录结构

良好的目录规范是高效协作的基础，本项目的文件结构如下：

```text
picture-frontend/
├── src/                # 核心源代码目录
│   ├── assets/         # 静态资源 (图片、全局样式、字体等)
│   ├── components/     # 全局公共组件 (如自定义上传按钮、弹窗等)
│   ├── views/          # 页面级路由组件 (各个具体的业务页面)
│   ├── router/         # Vue Router 路由配置
│   ├── stores/         # Pinia 状态管理中心
│   ├── utils/          # 全局通用工具函数 (如 axios 封装、时间格式化等)
│   ├── api/            # 集中管理的后端接口请求文件 (可能由 openapi 生成)
│   ├── App.vue         # 根组件
│   └── main.ts         # 项目入口文件
├── public/             # 静态资源，不会经过 Vite 编译
├── env.d.ts            # TypeScript 环境变量声明
├── vite.config.ts      # Vite 构建与代理配置
├── tsconfig.*.json     # TypeScript 编译配置体系
├── eslint.config.js    # ESLint 代码校验配置
└── package.json        # 项目依赖与 npm 脚本说明
```

---

## ⚙️ 安装

### 环境要求

- **Node.js**: 16.x 或更高版本 (推荐使用 18.x 或 20.x 的 LTS 版本)
- **IDE 推荐**: [VSCode](https://code.visualstudio.com/) + [Vue - Official (原 Volar)](https://marketplace.visualstudio.com/items?itemName=Vue.volar) 插件 (注意：请禁用过时的 Vetur 插件以获得最佳的 TS 支持)。

### 获取项目

1. 将仓库克隆到本地：
   ```bash
   git clone [https://github.com/yuanyu-1016/picture-frontend.git](https://github.com/yuanyu-1016/picture-frontend.git)
   ```

2. 进入前端目录：
   ```bash
   cd picture-frontend
   ```

3. 安装项目依赖：
   ```bash
   npm install
   ```

---

## 🚀 使用

### 开发环境运行

执行以下命令启动本地开发服务器。Vite 将提供极速的热重载支持：

```bash
npm run dev
```
> **提示**：如果在对接本地后端时遇到跨域问题，请检查 `vite.config.ts` 中的 `proxy` 代理配置是否与后端的运行端口（如 `localhost:8080`）一致。

### 生产环境构建

当项目准备发布时，执行以下命令进行类型检查、代码编译与压缩混淆：

```bash
npm run build
```
构建产物将会输出到 `dist/` 目录中，您可以将其部署到 Nginx 或任意静态资源托管服务器上。

### 代码规范检查

在提交代码前，建议运行代码质量检查工具：

```bash
npm run lint
```

---

## 🛠️ 支持

如果您在使用或二次开发过程中遇到任何问题，欢迎通过以下渠道交流：

- 提交问题至 [Issues 页面](https://github.com/yuanyu-1016/picture-frontend/issues)。
- 提出优化建议 (Feature Request) 或提交 Bug 反馈。

---

## 🤝 贡献

前端项目的完善同样离不开开源社区的参与。如果您希望为项目添加新的 UI 组件或优化现有交互，请按以下步骤操作：

1. Fork 本仓库。
2. 创建您的特性分支：`git checkout -b feature/CoolUI`
3. 提交您的更改：`git commit -m 'feat: Add a cool UI component'`
4. 推送至该分支：`git push origin feature/CoolUI`
5. 开启一个 Pull Request (PR)。

---

## 👨‍💻 作者

**何元玉 (@yuanyu-1016)**

- **GitHub**: [https://github.com/yuanyu-1016](https://github.com/yuanyu-1016)
- **专注领域**: AI 应用开发开发、Java 研发、复杂系统架构设计

---

## 📄 认证

本项目采用 [MIT License](https://opensource.org/licenses/MIT) 进行开源认证。

> **免责声明**：使用本项目的源码时，请遵循相关开源协议，保留原作者的版权声明。

---
<p align="center">
  <i>如果这个前端项目对您有帮助，欢迎给一个 ⭐️ 鼓励一下！</i>
</p>
