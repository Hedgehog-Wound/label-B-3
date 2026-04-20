# 现代 Web 应用前端 (Modern Web Frontend)

本项目是一个基于 Vue3 和 Arco Design 构建的现代化前端应用，具备极致的视觉体验和工程化标准。

## 🛠 技术栈
- **Framework**: Vue 3 (Composition API)
- **Build Tool**: Vite
- **UI Library**: Arco Design
- **Language**: TypeScript
- **State Management**: Pinia
- **Router**: Vue Router
- **CSS**: Vanilla CSS (Modern CSS features)

## 🚀 启动指南 (How to Run)
1. 确保已安装 [Docker](https://www.docker.com/)。
2. 在项目根目录执行以下命令：
   ```bash
   docker compose up --build
   ```
3. 等待容器构建并启动完成。

## 🔗 服务地址 (Services)
- **Frontend**: [http://localhost:3000](http://localhost:3000)

## 🎨 核心特性
- **现代未来感 UI**: 采用浅色渐变背景，合理的留白与排版，极具视觉呼吸感。
- **响应式布局**: 完美适配 PC 端与移动端，确保多终端一致性体验。
- **高性能**: 基于 Vite 的极致构建速度，Alpine 镜像优化容器体积。
- **工程化标准**: 严格的 TypeScript 类型检查与容器化交付流程。

---

## 🐳 Docker 镜像配置
项目采用多阶段构建（Multi-stage build）优化镜像大小：
- **构建阶段**: 使用 `node:20-alpine` 进行依赖安装与代码构建。
- **运行阶段**: 使用 `nginx:alpine` 提供高效的静态资源服务。
