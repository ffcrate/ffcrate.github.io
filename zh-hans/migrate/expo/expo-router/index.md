# Expo 路由器 — FFCrate

· 部分报道

12,051,432 npm ^ 2026-11-26 – 2026-12-02. [指标来源](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-router)的expo-router下载.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `app, _layout.tsx, [id].tsx` | `file_routes!, LayoutMatch, recognize` |
| `router.push, router.replace, Tabs` | 导航软件和标签模型 |
| `Stack.Protected, Link, initialRouteName` | 深链接和路径验证 |

## 移植步骤

匹配 app /s,称为布局,动态片段,堆栈和安全的路由。通过注册的深链路通过外部 URL,并通过输入的 API 传递参数 。

### 文件、设置和布局

保存公共分区和布局。 路由组、 默认页面和输入的ID 匹配 。

`route_params.rs`

```rust
use ffcrate::{Node, View, file_routes, routing, view};

// index.rs exports PAGE = "orders"; orders/[id].rs exports PAGE = "order".
file_routes!("examples/migration_routes", ROUTES, &'static str);

fn screen(view: &View) -> Node {
    let title = match routing::recognize(ROUTES, &view.route) {
        Some(route) => match route
            .param("id")
            .and_then(|id| id.parse::<u64>().ok())
            .filter(|id| *id > 0)
        {
            Some(id) => format!("Order {id}"),
            None if route.route.page == "orders" => "Orders".to_owned(),
            None => "Order not found".to_owned(),
        },
        None => "Page not found".to_owned(),
    };
    view! { <Heading level={1} text={title} /> }
}
```

**检查修改**

一个直接的URL打开想要的内容和 shell.

### 过渡、制表符和返回

选择何时创建新记录以及何时替换顶部记录。每个标签都有其堆栈状态。

`routing.rs`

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

**检查修改**

替换后返回时,请检查上页是否缺失.

[示例参考](/zh-hans/libraries/routing/)

### 受保护的路线和滴水池

检查外部 URL 的类型和内容。 将等待屏幕的 URL 保存到您签名为止, 并将 API 授权保存在服务器上 。

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**检查修改**

重复从关闭的浏览器开始并返回的冷却.

## 验证结果

检查链接转发,标签内的路由,开放授权启动,以及SSR用于公共URL.

## FFCrate 支持的功能

有一些原始路线,NuclientTabs,卫视,一些布局设计因API而异.

[FFCrate 文档](/zh-hans/libraries/routing/) · [主要来源](https://docs.expo.dev/router/introduction/)
