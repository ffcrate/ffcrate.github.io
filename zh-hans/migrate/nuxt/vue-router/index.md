# Vue 路由器 ^ FFCrate

图书馆 · 可移动

4,715颗恒星 GitHub → Vue 路由器 4,在 2026-12-04. [指标来源](https://github.com/vuejs/router) 星等为4等.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `createRouter, path, useRoute` | `file_routes!, recognize` |
| `RouterView, beforeEach, KeepAlive` | `LayoutMatch, NavigationStack, guard` |

## 移植步骤

在 FFCrate 和 Slot 的路由表上附加命名路径、嵌入输出和参数。将来自 Each 之前的脚本存储为应用程序路由器的检查 。

### 路线和参数

保存路线,类型参数和404. 命名路线的特性,安排连接形成功能.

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

比较静态和动态路径的交叉点.

### 路由器View, 守护和后方

描述哪个页面正在通过转换, 哪些检查正在屏蔽登录。 KeepAlive 在堆栈中表达实例数据 。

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

取消警卫入口并检查历史.

[示例参考](/zh-hans/libraries/routing/)

## 验证结果

检查底线路径, 更改参数为同一实例, 守护和历史 。

## FFCrate 支持的功能

下载组件和保持留守Vue在NavigationStack中被屏幕身份管理所取代.

[FFCrate 文档](/zh-hans/libraries/routing/) · [主要来源](https://router.vuejs.org/guide/)
