# 二氧化二氮路由器 → FFCrate

· 部分报道

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Routable, Route, Layout` | 文件_路由!, 识别和输入参数 |
| `Link, use_navigator, navigation history` | `Link, NavigationStack, deep links` |

## 移植步骤

匹配 Routable enum, exutlet, 和 use_navigator 的路由文件, 键入参数, 和 NavigationStack.

### 类型、enum和嵌套路线

保存 URL 形状和路由映射,不要依赖宏兼容性,将嵌套布局移动到分支之间.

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

检查 404, %- 编码参数和嵌入区段.

### 链接和导航

比较堆栈/ 窗口范围、 浏览器回放和地址栏。 给每个实例自己的密钥 。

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

检查推,替换,并恢复上一个记录.

[示例参考](/zh-hans/libraries/routing/)

## 验证结果

检查巢穴布局,回,交叉深链接并保存设置.

## FFCrate 支持的功能

二氧化二氮的路由树和宏与FFCrate不直接兼容.

[FFCrate 文档](/zh-hans/libraries/routing/) · [主要来源](https://dioxuslabs.com/learn/0.7/essentials/router/)
