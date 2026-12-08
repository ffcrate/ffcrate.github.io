# 导航与深层链接

匹配文件路由，返回时保留页面状态，并通过深层链接打开应用。

平台 — macOS → Windows → Web.

`NavigationStack` 分别保存每个条目的草稿、焦点和滚动位置。返回时重新打开上一个条目及其状态。

桌面端注册 URL scheme，让系统把深层链接交给应用。浏览器中由路由器匹配路径和参数并处理历史记录。

## 快速开始

macOS 或 Windows · 从根存储

```sh
cargo run --locked --offline -p ffcrate-gallery
```

在 File layouts 中，输入字符串，转到杂志，然后在 Summary 和 Details 之间切换。

## JSX

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

## 使用量

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|_| {
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

## Rust API

### 文件路线

- [`file_routes!`](/api/rust/ffcrate/macro.file_routes.html) - 组装阶段的表征路线.
- [`recognize`](/api/rust/ffcrate/routing/fn.recognize.html) 查找路由及其动态参数.
- [`Match::render_layouts`](/api/rust/ffcrate/routing/struct.Match.html#method.render_layouts) - 在嵌入的槽中插入页面.
- [`Match::dispatch_layouts`](/api/rust/ffcrate/routing/struct.Match.html#method.dispatch_layouts) - 将动作传递给活动 shell 的处理者.

### 流程和过渡

- [`NavigationStack`](/api/rust/ffcrate/struct.NavigationStack.html)存储模型中屏幕的序列实例.
- [`NavigationStack::render`](/api/rust/ffcrate/struct.NavigationStack.html#method.render) - 将性能链接到当前堆栈记录.
- [`Screen::key`](/api/rust/ffcrate/struct.Screen.html#method.key) 从特定屏幕的身份中删除节点密钥.
- [`DeepLinks`](/api/rust/ffcrate/struct.DeepLinks.html) - 分析申请登记的联系与核查.

## 限制

- 在浏览器中，转换在页面历史上运行. 要从浏览器返回本地应用程序，请注册您的 URL 图表在操作系统包中。
