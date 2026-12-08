# DevTools

检查已挂载的树，编辑支持的 Hook 值，并分析渲染、内存和各线程的回调频率。

平台 — macOS → Windows → Web.

在调试构建中选择已挂载节点，检查 Hook 状态槽并编辑检查器支持的值。分析器记录组件计算耗时和树的变更。

每个线程图显示每秒完成的显示或事件循环回调次数。内存和视图数量有单独计数。

## 快速开始

Debug 档案 · 从根存储

```sh
FFCRATE_WEB_PROFILE=web-dev ./scripts/build-web-storybook.sh target/storybook-web-dev
./target/web-dev/ffcrate-web-storybook serve target/storybook-web-dev 127.0.0.1:4387
```

打开 Counter 并点击 Inspect。在 Components 中选择 CounterView，然后在 Profiler 中记录下一次变更。

## JSX

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0_u32);
    let next = on_press(|e| {
        count.update(e, |value| value.saturating_add(1))
    });
    let current = *count.get();
    use_debug_value(|| current.to_string());

    let row = |value| view! { <Text key={22} text={format!("Actions: {value}")}/> };
    let previous = Dom::new(&row(current.saturating_sub(1)));
    let patch = Dom::new(&row(current)).patches(&previous);
    view! {
        <Column gap={9.0}>
            {row(current)}
            <Button key={next} action={next} label="Update one node"/>
            <Text wrap={true} text={patch} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

## 使用量

```rust
use ffcrate::{Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0_u32);
    let next = on_press(|e| {
        count.update(e, |value| value.saturating_add(1))
    });
    let current = *count.get();
    use_debug_value(|| current.to_string());

    let row = |value| view! { <Text key={22} text={format!("Actions: {value}")}/> };
    let previous = Dom::new(&row(current.saturating_sub(1)));
    let patch = Dom::new(&row(current)).patches(&previous);
    view! {
        <Column gap={8.0}>
            {row(current)}
            <Button key={next} action={next} label="Update one node"/>
            <Text wrap={true} text={patch}/>
        </Column>
    }
}
```

## Rust API

### 连接和树

- [`Application::devtools`](/api/rust/ffcrate/desktop/struct.Application.html#method.devtools) - 连接检查员到调试主机.
- [`Inspector`](/api/rust/ffcrate/devtools/struct.Inspector.html) - 树的图片,状态和计算.
- [`Scope::use_debug_value`](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_debug_value) 选定副本的名称和值。

### 流量和测量

- [`ThreadMonitor::probe`](/api/rust/ffcrate/devtools/struct.ThreadMonitor.html#method.probe) - 注册应用程序控制流.
- [`ThreadProbe`](/api/rust/ffcrate/devtools/struct.ThreadProbe.html) - 收集流周期的反馈.
- [`FrameCounter`](/api/rust/ffcrate/devtools/struct.FrameCounter.html) 收集回调执行的频率.

## 限制

- 网页面板测量了 ReygeAnimationFrame 的主要流量和注册的 Web 工人。
