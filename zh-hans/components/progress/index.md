# Progress

显示已完成比例，或在总量未知时显示进行中状态。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/progress/) · [内建实例](/playground/embed/components/progress/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, fraction: f32) -> Node {
    let id = cx.action("reading");
    view! { <Progress key={id} value={fraction} label="Reading the report"/> }
}
```

## 示例

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn progress(cx: &mut Scope<'_>) -> Node {
    let percent = use_state(|| 25_u32);
    let advance = on_press(|e| percent.update(e, |n| (n + 25).min(100)));
    view! {
        <Column gap={12.0}>
            <Progress key={18} value={*percent.get() as f32 / 100.0}
                      text={format!("{}%", percent.get())}/>
            <Button key={advance} action={advance} label="Added 25%"/>
        </Column>
    }
}
```

## 方法

- `value`(`f32`)——最终数字限制在0....1范围内.
- `size`(`ProgressSize`)——4,8或12个逻辑像素的高度.
- `text / label`(`impl Into<String>`)——可见的签名和单独的可访问名称.
- `color / loading`(`ColorRole / bool`)——投彩和条形动画的角色.

### 已知的量

例如，在 100 个记录中使用 60 个`value(0.6)`。

### 未知的数量

保持值空白，直到服务器准备结果，并且操作大小不明`loading(true)`在份额已知时将带添加到填充部分。

[Rust API](/api/rust/ffcrate/struct.Progress.html)
