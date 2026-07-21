# Trait 特征

!!! note "概念讲解"
    **Trait** 定义了一组"能力"（方法签名），类型通过实现 trait 来获得这些能力。它类似其它语言的接口（interface），但更强大：可以有默认实现、可以作为参数/返回值约束、可以条件实现。Trait 是 Rust 抽象体系的粘合剂。

## 定义 Trait

官方 Book 的例子：一个"可摘要"的能力，各种媒体类型都能提供摘要：

```rust
pub trait Summary {
    fn summarize(&self) -> String;
}
```

`trait` 关键字 + 一组方法签名。没有方法体——只描述"能做什么"，不描述"怎么做"。

## 为类型实现 Trait

```rust
pub struct NewsArticle {
    pub headline: String,
    pub location: String,
    pub author: String,
    pub content: String,
}

impl Summary for NewsArticle {
    fn summarize(&self) -> String {
        format!("{}，by {}（{}）", self.headline, self.author, self.location)
    }
}

pub struct Tweet {
    pub username: String,
    pub content: String,
}

impl Summary for Tweet {
    fn summarize(&self) -> String {
        format!("{}: {}", self.username, self.content)
    }
}
```

使用上与普通方法无异：

```rust
let tweet = Tweet {
    username: String::from("horse_ebooks"),
    content: String::from("当然，众所周知……"),
};
println!("1 条新推文：{}", tweet.summarize());
```

## 默认实现

trait 可以提供默认方法体，实现者可以"按需覆盖"：

```rust
pub trait Summary {
    fn summarize_author(&self) -> String;

    // 默认实现：可以调用同 trait 的其它方法
    fn summarize(&self) -> String {
        format!("（阅读更多：{}……）", self.summarize_author())
    }
}

impl Summary for Tweet {
    fn summarize_author(&self) -> String {
        format!("@{}", self.username)
    }
    // summarize 用默认实现即可
}
```

## Trait 作为参数：`impl Trait` 与 Trait Bound

需求：写一个函数，接受任何"可摘要"的类型。

```rust
pub fn notify(item: &impl Summary) {
    println!("突发新闻！{}", item.summarize());
}
```

`&impl Summary` 是语法糖，等价于完整的 **trait bound** 写法：

```rust
pub fn notify<T: Summary>(item: &T) {
    println!("突发新闻！{}", item.summarize());
}
```

!!! note "什么时候用哪种？"
    - 参数少、约束简单 → `impl Trait` 简洁。
    - 多个参数、要表达"两个参数必须是**同一种**实现了 Summary 的类型" → 必须用泛型 + trait bound：
    ```rust
    pub fn notify<T: Summary>(item1: &T, item2: &T) { ... }
    ```

### 多个约束：`+`

```rust
pub fn notify(item: &(impl Summary + Display)) { ... }
// 或
pub fn notify<T: Summary + Display>(item: &T) { ... }
```

### `where` 子句：约束太多时保持可读性

```rust
// 写法一：约束堆在尖括号里，难读
fn some_function<T: Display + Clone, U: Clone + Debug>(t: &T, u: &U) -> i32 { ... }

// 写法二：where 子句，清爽
fn some_function<T, U>(t: &T, u: &U) -> i32
where
    T: Display + Clone,
    U: Clone + Debug,
{
    ...
}
```

## Trait 作为返回值

```rust
fn returns_summarizable() -> impl Summary {
    Tweet {
        username: String::from("horse_ebooks"),
        content: String::from("当然，众所周知……"),
    }
}
```

!!! warning "`impl Trait` 返回值只能返回一种具体类型"
    ```rust
    fn returns(switch: bool) -> impl Summary {
        if switch {
            NewsArticle { ... }
        } else {
            Tweet { ... } // ❌ 编译错误：两种类型
        }
    }
    ```
    编译器需要确定唯一的返回类型。需要"运行时决定返回哪种 trait 实现"时，用 trait 对象 `Box<dyn Summary>`（见 [面向对象与模式](../高级主题/24-面向对象与模式.md)）。

## 条件实现：只为满足条件的类型实现方法

标准库中的经典模式：**只为实现了某 trait 的泛型类型实现某方法**：

```rust
use std::fmt::Display;

struct Pair<T> {
    x: T,
    y: T,
}

impl<T> Pair<T> {
    fn new(x: T, y: T) -> Self {
        Self { x, y }
    }
}

// 只有 T 同时实现了 Display + PartialOrd 时，Pair<T> 才有 cmp_display 方法
impl<T: Display + PartialOrd> Pair<T> {
    fn cmp_display(&self) {
        if self.x >= self.y {
            println!("最大的是 x = {}", self.x);
        } else {
            println!("最大的是 y = {}", self.y);
        }
    }
}
```

反过来，标准库还会"为所有实现了某 trait 的类型实现另一个 trait"（blanket implementation）：

```rust
// 标准库源码：任何实现了 Display 的类型自动获得 ToString
impl<T: Display> ToString for T { ... }
```

这就是为什么你能对任何能 `Display` 的值直接调用 `.to_string()`。

## 孤儿规则（Orphan Rule）

!!! quote "铁律"
    只有当 **trait 或类型至少有一个定义在当前 crate** 时，才能为该类型实现该 trait。

    - ✅ 为自己的 `Tweet` 实现外部的 `Summary`（类型是本地的）
    - ✅ 为外部类型实现自己的 trait（trait 是本地的）
    - ❌ 为外部类型实现外部 trait（如给 `Vec<T>` 实现 `Display`）——两个都是别人的，不允许

这条规则保证不同 crate 的实现不会冲突。想绕过它，用 newtype 模式（包一层本地结构体）。

## 常见陷阱

!!! warning "注意"
    - 方法报"not found"：八成是没 `use` 对应的 trait，或没为该类型实现。
    - 违反孤儿规则：考虑 newtype 包装。
    - 泛型函数缺约束：读编译器提示，逐个补齐 trait bound。
    - `impl Trait` 返回值看似灵活，但**一个函数只能返回一种具体类型**。

## 小结

- `trait` 定义能力；`impl Trait for Type` 提供实现；默认实现减少重复。
- `impl Trait` / `<T: Trait>` / `where` 三种方式表达约束。
- 条件实现 + blanket implementation 是标准库高度复用的秘密。
- 孤儿规则限制跨 crate 实现，避免冲突。

下一章：[生命周期](19-生命周期.md)
