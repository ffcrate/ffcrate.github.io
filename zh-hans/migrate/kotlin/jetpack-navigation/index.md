# AndroidX 导航 → FFCrate

· 部分报道

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `NavHost, composable(), navArgument` | 文件_路由!,路线和类型检查 |
| `popBackStack, SavedStateHandle` | 导航组件和翻新模型 |

## 移植步骤

重写图表目的地,参数,保存状态控件和系统回到路由和NavigationStack. Save App Link过滤器和标识符用于冷启动.

### NaveGraph 和路由参数

将图的配置分为文件路由、布局和参数的清晰读取。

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

检查强制设置和 404.

### 保存状态手提箱和 Android 返回

将录制状态传送到其实例密钥中。 将硬件按钮和系统激活处理分开保存 。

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

重启后用恢复的屏幕检查回来.

[示例参考](/zh-hans/libraries/routing/)

## 验证结果

运行重启,深链接到嵌入的屏幕和系统后用一个打开的键盘.

## FFCrate 支持的功能

预言回溯和自动序列化保存的StateHandle需要校验和适配器.

[FFCrate 文档](/zh-hans/libraries/routing/) · [主要来源](https://developer.android.com/guide/navigation)
