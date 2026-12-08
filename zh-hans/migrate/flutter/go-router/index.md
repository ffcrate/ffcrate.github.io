# gone_router – FFCrate 自动调制解调器

· 部分报道

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `GoRoute, goNamed, pathParameters` | `file_routes!, Match::param` |
| `ShellRoute, StatefulShellRoute, redirect` | 布局匹配、 挂起标签、 守护 |

## 移植步骤

匹配 GoRoute/ ShellRoute/ 重定向、 路径和查询与 UI 和 Auth 闸门连接的路由文件。 请检查两个独立的堆栈以获取制表板 。

### 路径和参数

将 URL 和命名的过渡保存为地址构建函数。 在请求前清除设置并检查 。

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

比较直接输入和错误的顺序ID.

### 壳体、转光和保存

描述为每个 shell 分支保存的堆栈 。 在直接链接前应用授权规则 。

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

切换标签,检查方向和返回.

[示例参考](/zh-hans/libraries/routing/)

## 验证结果

比较直接的 URL, 背面, 保存标签堆栈, 登录后推迟深层链接 。

## FFCrate 支持的功能

内嵌壳体及其还原应明确表示.

[FFCrate 文档](/zh-hans/libraries/routing/) · [主要来源](https://pub.dev/packages/go_router)
