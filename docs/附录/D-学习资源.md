# 附录 D：学习资源

## 官方文档（首要推荐）

| 资源 | 说明 |
| --- | --- |
| [The Rust Programming Language](https://doc.rust-lang.org/stable/book/) | 官方"红宝书"，本教程的主要参考来源 |
| [Rust By Example](https://doc.rust-lang.org/stable/rust-by-example/) | 通过大量代码示例学习 |
| [标准库 API 文档](https://doc.rust-lang.org/stable/std/) | 查 API 的权威来源 |
| [The Rust Reference](https://doc.rust-lang.org/stable/reference/) | 语言规范参考（更底层） |
| [The Cargo Book](https://doc.rust-lang.org/stable/cargo/) | Cargo 完整文档 |
| [Rust Edition Guide](https://doc.rust-lang.org/stable/edition-guide/) | Edition 差异说明 |

## 练习平台

| 平台 | 说明 |
| --- | --- |
| [Rustlings](https://github.com/rust-lang/rustlings) | 官方交互式练习，修复编译错误学语法 |
| [Rust Playground](https://play.rust-lang.org/) | 在线运行 Rust，无需安装 |
| [Exercism Rust Track](https://exercism.org/tracks/rust) | 有导师点评的练习题 |
| [LeetCode](https://leetcode.cn/) | 用 Rust 刷算法题 |

## 进阶阅读

| 资源 | 说明 |
| --- | --- |
| [The Rustonomicon](https://doc.rust-lang.org/stable/nomicon/) | Unsafe Rust 的黑暗艺术 |
| [Async Book](https://rust-lang.github.io/async-book/) | 异步编程官方指南 |
| [Rust Performance Book](https://nnethercote.github.io/perf-book/) | 性能优化指南 |
| [Command Line Applications in Rust](https://rust-cli.github.io/book/) | 用 Rust 写 CLI 工具 |
| [Rust Embedded Book](https://doc.rust-lang.org/stable/embedded-book/) | 嵌入式开发 |

## 社区

| 平台 | 说明 |
| --- | --- |
| [Rust 中文社区](https://rustcc.cn/) | 中文资讯、翻译文章 |
| [Rust 论坛](https://users.rust-lang.org/) | 官方用户论坛（英文） |
| [Reddit r/rust](https://www.reddit.com/r/rust/) | 社区讨论 |
| [This Week in Rust](https://this-week-in-rust.org/) | 每周 Rust 动态 |
| [crates.io](https://crates.io/) | 官方包仓库，找库的好地方 |

## 常用第三方 crate

| 类别 | 推荐 |
| --- | --- |
| Web 框架 | `axum`、`actix-web`、`rocket` |
| 异步运行时 | `tokio`、`async-std` |
| 序列化 | `serde`、`serde_json` |
| 错误处理 | `anyhow`（应用）、`thiserror`（库） |
| CLI 参数 | `clap` |
| 日志 | `tracing`、`log` |
| 数据库 | `sqlx`、`diesel` |
| HTTP 客户端 | `reqwest` |

## 本教程与官方文档的关系

本教程基于官方文档（TRPL、Rust By Example、标准库文档）**重新组织**，特点：

- ✅ 面向中文学习者的语言习惯重新编写
- ✅ 按"快速上手 → 基础 → 核心 → 进阶 → 高级 → 实战"的路径组织
- ✅ 每章增加"常见陷阱"板块，汇总新手高频错误
- ✅ 代码示例配有逐行注释和通俗解释
- ✅ 可直接 `mkdocs serve` 本地预览

建议把本教程作为主线，官方 Book 作为补充参考——遇到不理解的细节，回到官方文档深入阅读。
