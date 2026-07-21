# Cargo 包管理器

本章目标：掌握 Rust 的"官方管家" Cargo 的核心用法，并用它完成第一个完整小项目——猜数字游戏。

!!! note "为什么需要 Cargo？"
    上一章我们用 `rustc` 编译单文件。但真实项目有几十个文件、十几个第三方依赖，还要跑测试、生成文档、发布版本……这些事全靠手工管理会疯掉。Cargo 把这些统一起来，是 Rust 生态体验远超 C/C++ 的关键原因之一。

## 创建项目

```bash
cargo new guessing_game   # 新建项目
cd guessing_game
```

生成的目录结构：

```text
guessing_game/
├── Cargo.toml    # 项目清单：名称、版本、依赖
└── src/
    └── main.rs   # 源码入口，已预置 Hello, world!
```

`Cargo.toml` 采用 [TOML](https://toml.io) 格式：

```toml title="Cargo.toml"
[package]
name = "guessing_game"
version = "0.1.0"
edition = "2024"

[dependencies]
```

- `[package]`：项目元信息。`edition` 是 Rust 的"版本套系"（2015/2018/2021/2024），用于在保持兼容的前提下引入新语法，新项目默认 2024。
- `[dependencies]`：依赖列表，目前为空。

!!! tip "`cargo new` 自动初始化 Git"
    `cargo new` 会顺手执行 `git init` 并生成 `.gitignore`（忽略 `target/`）。不想用 Git 可以加 `--vcs none`。

## 日常四板斧

在 `guessing_game` 目录内：

```bash
cargo run      # 编译（如有改动）并运行 —— 开发时最常用
cargo check    # 只检查能否编译，不生成可执行文件 —— 最快，写代码时高频使用
cargo build    # 编译（debug 模式，产物在 target/debug/）
cargo build --release  # 发布模式编译，带优化（产物在 target/release/）
```

| 命令 | 场景 |
| --- | --- |
| `cargo check` | 写代码过程中快速确认"能不能编译"，速度比 build 快数倍 |
| `cargo run` | 本地开发调试 |
| `cargo build --release` | 交付/部署。会开启全部优化，编译慢但运行快得多 |

另外两个高频命令：

```bash
cargo test     # 运行测试（详见「自动化测试」一章）
cargo fmt      # 一键格式化全部代码
cargo clippy   # 静态检查，给出改进建议
```

## 添加依赖：实战猜数字游戏

我们来写官方 Book 第二章的经典练习：程序随机生成 1~100 的整数，玩家输入猜测，程序提示"大了/小了"，直到猜中。

Rust 标准库没有随机数功能，需要引入社区的 `rand` crate（Rust 中"包"叫 **crate**）。在 `Cargo.toml` 的 `[dependencies]` 下添加：

```toml title="Cargo.toml"
[dependencies]
rand = "0.9"
```

`rand = "0.9"` 使用语义化版本，含义是"兼容 0.9.x 的最新版本"。下次构建时 Cargo 会自动从 [crates.io](https://crates.io)（Rust 官方包仓库）下载并锁定版本到 `Cargo.lock`。

!!! warning "`Cargo.lock` 要不要提交到 Git？"
    - **可执行程序**：提交。保证每个人、每台服务器构建出完全相同的依赖版本。
    - **库（library）**：不提交。由使用者决定版本。

## 完整代码

把 `src/main.rs` 替换为：

```rust title="src/main.rs"
use std::cmp::Ordering;
use std::io;

use rand::Rng;

fn main() {
    println!("猜数字游戏！");

    // 生成 1..=100 的随机数（闭区间，包含 100）
    let secret_number = rand::rng().random_range(1..=100);

    loop {
        println!("请输入你的猜测：");

        // String::new() 创建空字符串；mut 表示可变
        let mut guess = String::new();

        io::stdin()
            .read_line(&mut guess) // &mut 传入可变引用，把输入写进 guess
            .expect("读取输入失败"); // 出错则直接崩溃并打印消息

        // trim() 去掉换行符；parse() 解析为 u32；出错则跳过本轮
        let guess: u32 = match guess.trim().parse() {
            Ok(num) => num,
            Err(_) => {
                println!("请输入数字！");
                continue;
            }
        };

        println!("你猜的是：{guess}");

        match guess.cmp(&secret_number) {
            Ordering::Less => println!("太小了！"),
            Ordering::Greater => println!("太大了！"),
            Ordering::Equal => {
                println!("猜对了！🎉");
                break;
            }
        }
    }
}
```

运行 `cargo run`，第一次构建会下载编译 `rand` 及其依赖，之后就能愉快地猜数字了。

## 代码里的新概念预告

这段代码用到了很多后面才会正式讲的概念，先混个脸熟：

| 代码 | 概念 | 详细讲解 |
| --- | --- | --- |
| `let mut guess` | 可变性（默认不可变） | [变量与可变性](../基础语法/04-变量与可变性.md) |
| `&mut guess` | 可变引用 | [引用与借用](../所有权系统/09-引用与借用.md) |
| `match ... { Ok => , Err => }` | 模式匹配 + `Result` | [枚举与模式匹配](../复合数据类型/12-枚举与模式匹配.md) |
| `1..=100` | 区间表达式 | [控制流](../基础语法/07-控制流.md) |
| `.expect(...)` | 错误处理 | [错误处理](../工程组织/15-错误处理.md) |

!!! note "`use` 的作用"
    `use std::io;` 把标准库的 `io` 模块引入当前作用域，之后可以直接写 `io::stdin()` 而不是 `std::io::stdin()`。详见 [包、Crate 与模块](../工程组织/14-包Crate与模块.md)。

## 常用 cargo 命令速查

```bash
cargo new <name>        # 新建二进制项目
cargo new --lib <name>  # 新建库项目
cargo doc --open        # 生成并打开项目+所有依赖的文档
cargo update            # 在语义化版本允许范围内升级依赖
cargo add <crate>       # 自动往 Cargo.toml 添加依赖（无需手编）
```

## 常见陷阱

!!! warning "注意"
    - 一定要在**项目根目录**（`Cargo.toml` 所在目录）执行 cargo 命令，否则报 `could not find Cargo.toml`。
    - `cargo build` 与 `cargo build --release` 产物完全不同：前者无优化、包含调试信息；后者才是交付用的。Benchmark 性能对比时必须用 `--release`。
    - 修改 `Cargo.toml` 依赖后无需手动命令，`cargo run/build` 会自动处理。

## 小结

- Cargo = 项目脚手架 + 构建工具 + 依赖管理 + 测试运行器 + 文档生成器。
- 记住 `cargo check` / `cargo run` / `cargo build --release` 三个命令的不同用途。
- 依赖写在 `Cargo.toml`，从 crates.io 下载，版本锁定在 `Cargo.lock`。

至此"快速上手"完成。下一部分进入语言本体：[基础语法](../基础语法/README.md)。
