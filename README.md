# Rust 中文教程 Wiki

基于 [Rust 官方文档](https://doc.rust-lang.org/stable/) 重新组织的中文学习教程，使用 MkDocs 构建。

## 本地预览

```bash
# 安装依赖（推荐使用虚拟环境）
pip install -r requirements.txt

# 启动本地服务器
mkdocs serve
```

打开浏览器访问 <http://127.0.0.1:8000>

## 构建静态站点

```bash
mkdocs build
```

生成的静态文件在 `site/` 目录，可直接部署到任何静态托管服务（GitHub Pages、Netlify、Vercel 等）。

## GitHub Pages 自动部署

仓库已配置 GitHub Actions（`.github/workflows/docs.yml`）：

- **push 到 main/master**：构建并以 `--strict` 模式部署到 GitHub Pages
- **Pull Request**：仅构建验证（`--strict` 保证无警告），不部署

首次使用需要在仓库 **Settings → Pages** 中将 Source 设为 **GitHub Actions**。

## 目录结构

```
rust-wiki/
├── mkdocs.yml          # MkDocs 配置
├── docs/               # 文档源文件
│   ├── index.md        # 首页
│   ├── 快速上手/       # 环境搭建、Hello World、Cargo
│   ├── 基础语法/       # 变量、数据类型、函数、控制流
│   ├── 所有权系统/     # 所有权、引用借用、切片
│   ├── 复合数据类型/   # 结构体、枚举、集合
│   ├── 工程组织/       # 模块、错误处理、测试
│   ├── 抽象与复用/     # 泛型、Trait、生命周期、闭包迭代器
│   ├── 高级主题/       # 智能指针、并发、宏、OOP
│   ├── 实战项目/       # minigrep、多线程 Web 服务器
│   └── 附录/           # 速查表、常见错误、学习资源
└── site/               # 构建输出（mkdocs build 生成）
```

## 特点

- 🎯 面向中文学习者重新组织，非逐字翻译
- 📚 覆盖从入门到精通的完整学习路径
- 💡 每章包含概念讲解、代码示例、常见陷阱
- 🔍 中文搜索、目录导航、Material 主题
- 📱 响应式设计，支持移动端和深色模式
