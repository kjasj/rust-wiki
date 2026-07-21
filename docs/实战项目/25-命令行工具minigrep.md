# 实战：命令行工具 minigrep

!!! note "项目目标"
    实现一个简化版 `grep`：在指定文件中搜索包含某个字符串的行，并打印出来。用法：

    ```bash
    cargo run -- 搜索词 文件名
    ```

    这个项目综合运用：命令行参数解析、文件读取、错误处理、迭代器、测试、模块化拆分。

## 第一步：接收命令行参数

```bash
cargo new minigrep
```

```rust title="src/main.rs"
use std::env;

fn main() {
    let args: Vec<String> = env::args().collect(); // 收集命令行参数
    let query = &args[1];     // args[0] 是程序名
    let file_path = &args[2];

    println!("搜索：{query}");
    println!("文件：{file_path}");
}
```

!!! warning "生产代码建议"
    真实项目用 [`clap`](https://crates.io/crates/clap) crate 做参数解析（支持 `--flag`、自动生成 help）。这里手动解析是为了学习所有权和错误处理。

## 第二步：读取文件

```rust
use std::env;
use std::fs;

fn main() {
    let args: Vec<String> = env::args().collect();
    let query = &args[1];
    let file_path = &args[2];

    let contents = fs::read_to_string(file_path)
        .expect("读取文件失败");
    println!("文件内容：\n{contents}");
}
```

## 第三步：重构——拆分关注点

把所有逻辑堆在 `main` 里难以维护。拆出 `Config` 结构体和 `run` 函数：

```rust title="src/main.rs"
use std::env;
use std::fs;
use std::process;

fn main() {
    let args: Vec<String> = env::args().collect();

    let config = Config::build(&args).unwrap_or_else(|err| {
        eprintln!("参数解析失败：{err}");
        process::exit(1);
    });

    if let Err(e) = run(config) {
        eprintln!("应用错误：{e}");
        process::exit(1);
    }
}

struct Config {
    query: String,
    file_path: String,
}

impl Config {
    fn build(args: &[String]) -> Result<Config, &'static str> {
        if args.len() < 3 {
            return Err("参数不足：需要 搜索词 和 文件名");
        }
        let query = args[1].clone();
        let file_path = args[2].clone();
        Ok(Config { query, file_path })
    }
}

fn run(config: Config) -> Result<(), Box<dyn std::error::Error>> {
    let contents = fs::read_to_string(config.file_path)?;
    println!("文件内容：\n{contents}");
    Ok(())
}
```

!!! tip "设计要点"
    - `Config::build` 返回 `Result`，把"参数不足"变成可恢复错误。
    - `run` 返回 `Result<(), Box<dyn Error>>`，用 `?` 传播所有错误。
    - `eprintln!` 把错误打到 **stderr**，与正常输出（stdout）分离——这样 `cargo run > output.txt` 不会把错误信息也写进文件。

## 第四步：模块化——拆出 lib.rs

把逻辑移到库 crate，`main.rs` 只做入口：

```rust title="src/lib.rs"
use std::error::Error;
use std::fs;

pub struct Config {
    pub query: String,
    pub file_path: String,
}

impl Config {
    pub fn build(args: &[String]) -> Result<Config, &'static str> {
        if args.len() < 3 {
            return Err("参数不足");
        }
        Ok(Config {
            query: args[1].clone(),
            file_path: args[2].clone(),
        })
    }
}

pub fn run(config: Config) -> Result<(), Box<dyn Error>> {
    let contents = fs::read_to_string(config.file_path)?;
    for line in search(&config.query, &contents) {
        println!("{line}");
    }
    Ok(())
}

/// 在内容中搜索包含 query 的行，返回匹配行的迭代器
pub fn search<'a>(query: &str, contents: &'a str) -> Vec<&'a str> {
    contents
        .lines()
        .filter(|line| line.contains(query))
        .collect()
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn one_result() {
        let query = "duct";
        let contents = "\
Rust:
safe, fast, productive.
Pick three.";
        assert_eq!(vec!["safe, fast, productive."], search(query, contents));
    }
}
```

```rust title="src/main.rs"
use std::env;
use std::process;
use minigrep::Config;

fn main() {
    let config = Config::build(&env::args().collect::<Vec<_>>())
        .unwrap_or_else(|err| {
            eprintln!("参数解析失败：{err}");
            process::exit(1);
        });

    if let Err(e) = minigrep::run(config) {
        eprintln!("应用错误：{e}");
        process::exit(1);
    }
}
```

!!! note "生命周期标注"
    `search<'a>(query: &str, contents: &'a str) -> Vec<&'a str>`：返回的行借自 `contents`（不是 `query`），所以 `contents` 和返回值共享生命周期 `'a`。

## 第五步：用迭代器改进

`env::args()` 返回的就是迭代器，直接用迭代器适配器替代下标访问：

```rust title="src/lib.rs"
impl Config {
    pub fn build(mut args: impl Iterator<Item = String>) -> Result<Config, &'static str> {
        args.next(); // 跳过程序名

        let query = args.next().ok_or("缺少搜索词")?;
        let file_path = args.next().ok_or("缺少文件名")?;

        Ok(Config { query, file_path })
    }
}
```

`main.rs` 中调用变得更简洁：

```rust
let config = Config::build(env::args()).unwrap_or_else(|err| { ... });
```

!!! tip "`ok_or` 把 `Option` 转 `Result`"
    `args.next()` 返回 `Option<String>`，`ok_or("...")` 在 `None` 时变成 `Err`，配合 `?` 传播——这是迭代器与错误处理的优雅结合。

## 第六步：环境变量控制大小写敏感

```rust title="src/lib.rs"
use std::env;

pub struct Config {
    pub query: String,
    pub file_path: String,
    pub ignore_case: bool,
}

impl Config {
    pub fn build(mut args: impl Iterator<Item = String>) -> Result<Config, &'static str> {
        args.next();
        let query = args.next().ok_or("缺少搜索词")?;
        let file_path = args.next().ok_or("缺少文件名")?;

        // 环境变量 IGNORE_CASE=1 时忽略大小写
        let ignore_case = env::var("IGNORE_CASE").is_ok();

        Ok(Config { query, file_path, ignore_case })
    }
}

pub fn run(config: Config) -> Result<(), Box<dyn std::error::Error>> {
    let contents = std::fs::read_to_string(config.file_path)?;
    let results = if config.ignore_case {
        search_case_insensitive(&config.query, &contents)
    } else {
        search(&config.query, &contents)
    };
    for line in results {
        println!("{line}");
    }
    Ok(())
}

pub fn search_case_insensitive<'a>(query: &str, contents: &'a str) -> Vec<&'a str> {
    let query = query.to_lowercase();
    contents
        .lines()
        .filter(|line| line.to_lowercase().contains(&query))
        .collect()
}
```

运行：

```bash
cargo run -- to poem.txt          # 区分大小写
IGNORE_CASE=1 cargo run -- to poem.txt  # 忽略大小写
```

## 完整测试

```rust title="src/lib.rs"
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn case_sensitive() {
        let query = "duct";
        let contents = "\
Rust:
safe, fast, productive.
Pick three.
Duct tape.";
        assert_eq!(vec!["safe, fast, productive."], search(query, contents));
    }

    #[test]
    fn case_insensitive() {
        let query = "rUsT";
        let contents = "\
Rust:
safe, fast, productive.
Pick three.
Trust me.";
        assert_eq!(
            vec!["Rust:", "Trust me."],
            search_case_insensitive(query, contents)
        );
    }
}
```

```bash
cargo test # 全部通过 ✅
```

## 项目总结

| 知识点 | 用在了哪里 |
| --- | --- |
| 所有权/借用 | `args` 迭代器、`search` 的生命周期标注 |
| 错误处理 | `Config::build` 返回 `Result`、`?` 传播、`unwrap_or_else` |
| 迭代器 | `args.next()`、`lines().filter().collect()` |
| 测试 | `search` 的单元测试、TDD 驱动开发 |
| 模块化 | lib.rs 放逻辑、main.rs 只做入口 |
| 闭包 | `filter(|line| ...)` |

## 小结

- 命令行工具的标准骨架：解析参数 → 读配置 → 执行逻辑 → 输出结果。
- 逻辑放 lib.rs 便于测试；main.rs 薄壳只做参数解析和错误处理。
- 迭代器 + `?` + `ok_or` 组合，让代码既简洁又健壮。

下一章：[多线程 Web 服务器](26-多线程Web服务器.md)
