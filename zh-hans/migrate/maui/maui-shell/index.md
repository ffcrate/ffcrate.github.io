# .NET MaUI Shell ^ FFCrate 互联网档案馆的存檔,存档日期2013-09-02.

API 和标准 —— 部分覆盖率

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `GoToAsync, Routing.RegisterRoute, QueryProperty` | 文件路由!, 识别和 DTO |
| `ShellItem, ShellSection, PopAsync` | 导航到区域 |

## 移植步骤

用 FFCrate 键匹配 URI 、 路由等级、 飞出和标签。 将一条路由移动到已有的主机上, 将其余的组分开堆栈 。

### 路线和查询

通过类型检查恢复准确的URL和商定的参数包。 不要将 Shell 对象转移至 Rust ABI 。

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

检查带有有效且无效参数的直接条目.

### 标签、堆栈和返回

根据状态分配标签堆栈,确定每个深度和时间对话框的返回命令.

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

更改标签并返回到上一个位置.

[示例参考](/zh-hans/libraries/routing/)

## 验证结果

检查后堆栈, 推迟链接, 标签回收, 以及订阅命令 。

## FFCrate 支持的功能

FFCrate 不创建本地的.NET MAUI Shell. 在节点执行面板模板.

[FFCrate 文档](/zh-hans/libraries/routing/) · [主要来源](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/shell/)
