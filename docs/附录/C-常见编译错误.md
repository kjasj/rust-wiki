# 附录 C：常见编译错误

新手最高频的编译错误及解决方案。

## E0384：给不可变变量赋值

```rust
let x = 5;
x = 6; // ❌
```

**解决**：`let mut x = 5;`

## E0382：使用已移动的值

```rust
let s = String::from("hello");
let s2 = s;
println!("{s}"); // ❌
```

**解决**：改用引用 `let s2 = &s;`，或 `let s2 = s.clone();`

## E0599：方法不存在

```rust
let v = vec![1, 2, 3];
v.push(4); // ❌ 如果 v 不可变
```

**解决**：`let mut v = ...`，或检查是否需要 `use` 对应 trait。

## E0502：可变借用与不可变借用冲突

```rust
let mut s = String::from("hello");
let r = &s;
s.push_str("!"); // ❌
println!("{r}");
```

**解决**：调整顺序，把读操作提前到写操作之前。

## E0106：缺少生命周期标注

```rust
fn longest(x: &str, y: &str) -> &str { // ❌
    if x.len() > y.len() { x } else { y }
}
```

**解决**：`fn longest<'a>(x: &'a str, y: &'a str) -> &'a str`

## E0277：trait bound 不满足

```rust
fn print_it<T>(x: T) {
    println!("{x}"); // ❌ T 没有 Display
}
```

**解决**：`fn print_it<T: std::fmt::Display>(x: T)`

## E0308：类型不匹配

```rust
let x: i32 = "hello"; // ❌
```

**解决**：检查类型是否一致，必要时用 `.parse()`、`.to_string()` 等转换。

## E0597：借用的值活得不够久

```rust
let r;
{
    let x = 5;
    r = &x; // ❌ x 即将被释放
}
println!("{r}");
```

**解决**：把 `x` 移到外层作用域，或返回值而非引用。

## 通用调试技巧

1. **读报错信息**：Rust 的报错通常包含原因 + 修复建议。
2. **`rustc --explain E0382`**：查看某个错误码的详细解释。
3. **`cargo clippy`**：比编译器更严格的静态检查，给出风格建议。
4. **`cargo expand`**：查看宏展开后的代码（需 `cargo install cargo-expand`）。
5. **最小化复现**：注释掉一半代码，逐步定位问题。
