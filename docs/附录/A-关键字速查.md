# 附录 A：关键字速查

## 当前使用的关键字

| 关键字 | 说明 | 示例 |
| --- | --- | --- |
| `as` | 类型转换 / 重命名 | `x as u8`、`use std::io as io` |
| `break` | 跳出循环 | `break 'outer` |
| `const` | 常量 | `const MAX: u32 = 100;` |
| `continue` | 跳过本轮循环 | |
| `crate` | 当前 crate 根路径 | `crate::module::func()` |
| `dyn` | trait 对象动态分发 | `Box<dyn Draw>` |
| `else` | 条件分支 | |
| `enum` | 枚举 | |
| `extern` | 外部函数/ crate | `extern crate rand;` |
| `false` | 布尔假 | |
| `fn` | 函数定义 | |
| `for` | 循环 | |
| `if` | 条件 | |
| `impl` | 实现块 | `impl Struct { ... }` |
| `in` | for 循环遍历 | `for x in iter` |
| `let` | 变量绑定 | |
| `loop` | 无限循环 | |
| `match` | 模式匹配 | |
| `mod` | 模块声明 | |
| `move` | 闭包获取所有权 | `move || { ... }` |
| `mut` | 可变 | `let mut x = 5;` |
| `pub` | 公开可见 | `pub fn`、`pub struct` |
| `ref` | 模式匹配中按引用绑定 | `Some(ref x)` |
| `return` | 返回 | |
| `Self` | 当前类型别名 | `Self { ... }` |
| `self` | 当前实例 | `&self`、`&mut self` |
| `static` | 静态变量/静态生命周期 | `static X: u32 = 5;` |
| `struct` | 结构体 | |
| `super` | 父模块路径 | `super::func()` |
| `trait` | trait 定义 | |
| `true` | 布尔真 | |
| `type` | 类型别名 / 关联类型 | `type Result<T> = ...` |
| `unsafe` | 不安全代码块 | `unsafe { ... }` |
| `use` | 引入路径 | `use std::collections::HashMap;` |
| `where` | 约束子句 | `where T: Display` |
| `while` | 条件循环 | |

## 保留关键字（未来可能使用）

`abstract`、`become`、`box`、`do`、`final`、`macro`、`override`、`priv`、`typeof`、`unsized`、`virtual`、`yield`、`async`、`await`、`try`

## 原始标识符

用 `r#` 前缀可以把关键字当普通标识符用：

```rust
let r#type = "foo"; // type 是关键字，加 r# 就能当变量名
```

实际场景：调用不同 edition 的 crate，或代码生成工具产生的标识符。
