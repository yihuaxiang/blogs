---
title: Rust 所有权与借用：用编译器设计安全的数据流
date: 2026-12-09 18:30:00
tags:
  - Rust
  - 内存安全
  - 编程语言
categories:
  - 工程实践
---

![Rust 所有权与借用示意图](/images/rust-ownership-borrowing/cover.jpeg)

很多内存问题来自“谁负责释放”“数据还能不能用”没有写进代码。Rust 把这些边界交给编译器检查。

<!-- more -->

## 先建立所有权模型

Rust 中每个值都有且只有一个所有者。所有者离开作用域时，值会自动释放；这就是 RAII。把一个值赋给另一个变量，默认会发生 **move**，旧变量随后失效：

```rust
let first = String::from("hello");
let second = first;       // 所有权移动
// println!("{first}");   // 编译错误：first 已不再拥有数据
println!("{second}");
```

`String` 包含堆指针、长度和容量。复制这些字段会造成两次释放，因此 Rust 选择移动。需要独立副本时，明确调用 `clone`。

![所有权移动示意图](/images/rust-ownership-borrowing/ownership.jpeg)

| 场景 | 默认行为 | 适合的表达 |
| --- | --- | --- |
| 整数、布尔值等小型值 | Copy | 直接赋值 |
| `String`、`Vec<T>` | Move | 转移唯一所有权 |
| 需要两份独立数据 | 显式复制 | `clone()` |
| 只读使用，不转移 | 借用 | `&T` |

## 借用让函数不接管数据

函数只想读取数据时，可以接收不可变引用：

```rust
fn length(text: &String) -> usize {
    text.len()
}

let message = String::from("rust");
let size = length(&message);
println!("{message}: {size}");
```

引用不拥有值，因此函数返回后原变量仍然有效。更通用的签名是 `&str`，它既能接收 `String` 的切片，也能接收字符串字面量：

```rust
fn first_word(text: &str) -> &str {
    text.split_whitespace().next().unwrap_or("")
}
```

可变借用使用 `&mut T`。同一时间只能存在一个可变借用，或者多个不可变借用，不能两者并存。这个规则避免了数据竞争：读者不会看到一半更新的数据，写者也不会与其他引用同时修改。

![借用规则示意图](/images/rust-ownership-borrowing/borrowing.jpeg)

## 生命周期是引用的有效范围

当函数返回引用时，编译器必须确认被引用的数据活得足够久。生命周期标注并不会延长对象寿命，只是在多个引用之间声明关系：

```rust
fn longer<'a>(left: &'a str, right: &'a str) -> &'a str {
    if left.len() >= right.len() { left } else { right }
}
```

这里的 `'a` 表示返回值与输入引用绑定。若返回局部变量的引用，编译器会拒绝，因为函数结束后局部变量已经被释放。

## 把规则转成工程习惯

先设计所有权，再设计函数参数：需要接管资源就传值，只读就传 `&T`，需要修改就传 `&mut T`。优先使用切片和迭代器，减少不必要的 `clone`。把编译器错误当作数据流提示，沿着“谁拥有它、谁借用了它、借用多久”定位问题。

当代码确实需要共享可变状态时，再选择 `Rc<RefCell<T>>` 或线程安全的 `Arc<Mutex<T>>`，并把运行时检查或锁竞争的成本明确记录下来。所有权系统的价值，不是让每段代码都零成本，而是让资源边界、并发边界和清理责任变成可检查的契约。
