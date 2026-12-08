# 标记宏

在 Rust 中编写 JSX 树，在编译时检查工具类和路由声明。

平台 — macOS → Windows → Web.

`view!` 将 JSX 标签和属性展开为 Rust 调用。花括号内是普通 Rust 表达式。

`classes!` 在编译时检查工具类名。`#[component]` 根据变量绑定给 Hook 槽命名。`file_routes!` 从文件构建路由表。

## 快速开始

macOS 或 Windows · 从根存储

```sh
cargo run --locked --offline -p ffcrate --example counter
```

一个完整的例子从 examples/counter.rs 收集了类似的标记 JSX 并显示了现场状态。

## JSX

```rust
use ffcrate::{Node, classes, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let ready = use_state(|| false);
    let toggle = on_press(|e| ready.update(e, |value| !value));
    let (rules, text) = if *ready.get() {
        (classes!("bg-accent text-on-accent"), "Report is ready")
    } else {
        (classes!("bg-control text-primary"), "Draft report")
    };

    view! {
        <Pressable key={toggle} action={toggle} class="p-3 rounded-lg">
            <Text text={text} class={rules} padding={12.0} radius={8.0}/>
        </Pressable>
    }
}
```

## 使用量

```rust
use ffcrate::{Node, classes, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let ready = use_state(|| false);
    let toggle = on_press(|e| ready.update(e, |value| !value));
    let (rules, text) = if *ready.get() {
        (classes!("bg-accent text-on-accent"), "Report is ready")
    } else {
        (classes!("bg-control text-primary"), "Draft report")
    };

    view! {
        <Pressable key={toggle} action={toggle} class="p-3 rounded-lg ripple">
            <Text text={text} class={rules} padding={8.0} radius={6.0}/>
        </Pressable>
    }
}
```

## Rust API

### 标签与风格

- [`view!`](/api/rust/ffcrate/macro.view.html)从打入的JSX标签中收集容器,内置控制和层层.
- [`classes!`](/api/rust/ffcrate/macro.classes.html) - 检查公用事业并返回一套规则。

### 组件和路线

- [`component`](/api/rust/ffcrate_macros/attr.component.html) – 链接钩子以槽名并注册DevTools的名称.
- [`file_routes!`](/api/rust/ffcrate/macro.file_routes.html) 在组装阶段从文件创建路由表.

## 限制

- 依赖于宏是通过 ffcrate. 属性和类在编译源时进行检查。
