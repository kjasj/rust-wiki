# 包、Crate 与模块

!!! note "概念讲解"
    项目一大，代码必须拆分组织。Rust 的模块系统有四个层次的概念，从大到小：
    - **Package（包）**：一个 `Cargo.toml` + 若干 crate，是 Cargo 构建/发布的最小单位。
    - **Crate（箱）**：编译的最小单位，可以是**二进制 crate**（有 `main`，生成可执行文件）或**库 crate**（被其它代码引用）。
    - **Module（模块）**：crate 内部的代码组织方式，控制路径、可见性与私有性。
    - **Path（路径）**：定位某个项（函数/结构体/模块）的方式，类似文件系统路径。

```mermaid
flowchart TD
    P["Package（一个 Cargo.toml）"] --> C1["库 crate（src/lib.rs，最多 1 个）"]
    P --> C2["二进制 crate（src/main.rs）"]
    P --> C3["更多二进制 crate（src/bin/*.rs）"]
    C1 --> M1["模块 front_of_house"]
    C1 --> M2["模块 back_of_house"]
```

## Package 与 Crate 的规则

- 一个 package **最多只能有一个库 crate**，可以有**任意多个二进制 crate**。
- `src/main.rs` 是二进制 crate 的 crate root（与 package 同名）。
- `src/lib.rs` 是库 crate 的 crate root（与 package 同名）。
- `src/bin/` 下的每个 `.rs` 文件都会编译成独立的二进制 crate。

```bash
cargo new my-project        # 二进制 package（只有 src/main.rs）
cargo new my-lib --lib      # 库 package（只有 src/lib.rs）
```

## 用模块组织代码

以官方 Book 的餐厅为例，在 `src/lib.rs` 中：

```rust title="src/lib.rs"
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
        fn seat_at_table() {}
    }

    mod serving {
        fn take_order() {}
        fn serve_order() {}
        fn take_payment() {}
    }
}
```

这形成一棵**模块树**：

```text
crate
 └── front_of_house
     ├── hosting
     │   ├── add_to_waitlist
     │   └── seat_at_table
     └── serving
         ├── take_order
         ├── serve_order
         └── take_payment
```

## 路径：绝对与相对

引用模块树中的项，用路径（`::` 分隔）：

```rust
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
    }
}

pub fn eat_at_restaurant() {
    // 绝对路径：从 crate 根开始
    crate::front_of_house::hosting::add_to_waitlist();
    // 相对路径：从当前模块开始
    front_of_house::hosting::add_to_waitlist();
}
```

!!! tip "选绝对还是相对？"
    官方惯例：调用函数时倾向于"父模块 + 函数名"的形式（如 `hosting::add_to_waitlist()`），既清晰又表明函数是外部定义的。移动代码时哪个改动小就用哪个，没有绝对优劣。

## 私有性边界：默认私有

!!! quote "可见性规则"
    - Rust 中所有项（函数、结构体、枚举、模块）**默认私有**——只有当前模块及其后代模块能访问。
    - `pub` 让项对**外部**可见；`pub mod` 让模块对外可见。
    - **父模块不能使用子模块的私有项，但子模块可以使用祖先模块的所有项。**

```rust
mod back_of_house {
    pub struct Breakfast {
        pub toast: String,      // toast 字段公开
        seasonal_fruit: String, // seasonal_fruit 字段私有
    }

    impl Breakfast {
        pub fn summer(toast: &str) -> Breakfast {
            Breakfast {
                toast: String::from(toast),
                seasonal_fruit: String::from("桃子"),
            }
        }
    }
}

pub fn eat_at_restaurant() {
    let mut meal = back_of_house::Breakfast::summer("黑麦");
    meal.toast = String::from("全麦"); // ✅ toast 是 pub
    // meal.seasonal_fruit = String::from("蓝莓"); // ❌ 私有字段
}
```

!!! warning "结构体/枚举的可见性细节"
    - `pub struct` 只是让"类型"公开，**字段仍默认私有**，需要逐个标 `pub`。这就是为什么常常提供构造函数（如 `summer`）。
    - `pub enum` 的**所有变体自动公开**——枚举变体不能单独设私有。

## `super` 与 `pub(in crate)` / `pub(crate)`

- `super::` 从父模块开始找（类似文件路径的 `..`）：

```rust
fn serve_order() {}

mod back_of_house {
    fn fix_incorrect_order() {
        cook_order();
        super::serve_order(); // 调用父模块（crate root）的函数
    }
    fn cook_order() {}
}
```

- `pub(crate)` 让项只在**当前 crate 内**公开，不暴露给外部使用者——库开发中非常常用。

## `use`：把路径引入作用域

每次写全路径太啰嗦，`use` 创建快捷方式：

```rust
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
    }
}

use crate::front_of_house::hosting; // 引入模块

pub fn eat_at_restaurant() {
    hosting::add_to_waitlist(); // 简洁
}
```

惯例：

| 引入什么 | 惯例 |
| --- | --- |
| 函数 | `use` 到**父模块**，调用时 `模块::函数()` |
| 结构体/枚举/其它项 | `use` 到**项本身**，直接用 `HashMap` |
| 同名冲突 | 用 `as` 重命名：`use std::io::Result as IoResult;` |

重导出：用 `pub use` 把内部路径暴露给外部用户，让外部无需知道内部结构：

```rust
pub use crate::front_of_house::hosting;
// 外部代码现在可以直接 restaurant::hosting::add_to_waitlist()
```

## 把模块拆到文件

模块长大后会想拆分成独立文件。规则：**模块名 = 文件名**。

```rust title="src/lib.rs"
mod front_of_house; // 告诉编译器：去找同名的文件加载

pub use crate::front_of_house::hosting;

pub fn eat_at_restaurant() {
    hosting::add_to_waitlist();
}
```

```rust title="src/front_of_house.rs"
pub mod hosting; // 继续拆：加载 front_of_house/hosting.rs
```

```rust title="src/front_of_house/hosting.rs"
pub fn add_to_waitlist() {}
```

目录结构：

```text
src/
├── lib.rs
├── front_of_house.rs
└── front_of_house/
    └── hosting.rs
```

!!! warning "`mod xxx;` 只声明一次"
    模块在模块树中只声明一次（`mod front_of_house;`），之后整个 crate 都能通过路径引用它。不要每个文件都重复声明同一个模块，否则会出现"模块重复定义"或找不到项的困惑。

## 使用外部 crate

在 `Cargo.toml` 添加依赖后，crate 名即可作为路径根：

```rust
use rand::Rng;

fn main() {
    let secret = rand::rng().random_range(1..=100);
    println!("{secret}");
}
```

标准库 `std` 也是外部 crate，只是自动可用。

## 常见陷阱

!!! warning "注意"
    - 忘记 `pub`：模块、函数、字段默认都私有，跨模块使用报错 `is private`。
    - `use` 不等于"导入并声明模块"——它只是快捷方式；模块声明用 `mod`。
    - 文件拆分后模块层级 = 目录层级，路径要对得上。
    - 库 crate 的根是 `src/lib.rs`，二进制的根是 `src/main.rs`；二进制 crate 想复用代码，通常把逻辑放进库 crate，main.rs 只做薄壳调用。

## 小结

- Package ⊃ Crate（1 库 + N 二进制）⊃ Module 树 ⊃ 路径定位。
- 默认私有，`pub` 开放；子模块可见祖先项，反之不行。
- `use` 引入路径、`pub use` 重导出、`mod xxx;` 把模块拆到同名文件。

下一章：[错误处理](15-错误处理.md)
