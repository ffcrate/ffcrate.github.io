# 反应路由器 ^ FFCrate

图书馆 · 可移动

56,660 GitHub 恒星,位于2026-12-04. [指标来源](https://github.com/remix-run/react-router) (中文(简体) ).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `createBrowserRouter, useParams, path params` | `file_routes!, recognize, Match::param` |
| `Outlet, index route, useOutletContext` | `_layout.rs, LayoutMatch, Context` |
| `loader, action, redirect, errorElement` | 路线合同,结果,悬疑 |
| `Link, useNavigate, replace, back` | 链接、 导航软件、 系统历史 |

## 移植步骤

在路由表中保留 URL、路径参数和查询参数。由服务加载数据，在场景中保存各页面的加载状态。

### 路线、参数和未找到

设定命令/ 命令/ id/ 从命令/ [id].rs 中选择路径, 并检查在下载前转换参数。 在浏览器端点, 请将 404 响应代码留待未知的页面 。

```tsx
import { createBrowserRouter, useParams } from "react-router";

function Order() {
  const { id } = useParams();
  return <h1>Order {id}</h1>;
}

export const router = createBrowserRouter([
  { path: "/", element: <h1>Orders</h1> },
  { path: "/orders/:id", element: <Order /> },
  { path: "*", element: <h1>Page not found</h1> },
]);
```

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

打开/命令1042/,/命令/无编号/和随机路径.

### 嵌入式布局和条件

将常见的标题和上下文放在分支的布局中。 将索引分支分开创建。 发送时应当提供孩子场景的上下文 。

`context.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Context, Scope},
    view,
};

static WORKSPACE: Context<&'static str> = Context::new("example.workspace", || "Unassigned");

#[component]
fn badge(cx: &mut Scope<'_>) -> Node {
    let workspace = use_context(&WORKSPACE);
    view! { <Text text={*workspace} /> }
}

#[component]
fn page(cx: &mut Scope<'_>) -> Node {
    let personal = use_state(|| false);
    let switch = on_press(|event| personal.update(event, |value| !value));
    let workspace = if *personal.get() { "Personal" } else { "Team" };
    let badge = cx.provide_context(&WORKSPACE, workspace, |cx| cx.child("badge", badge));
    view! {
        <View class="gap-2">
            {badge}
            <Button action={switch} label="Switch workspace" />
        </View>
    }
}
```

**检查修改**

在孩子的页面之间,检查一般草稿.

[示例参考](/zh-hans/libraries/hooks/#api)

### 装入器、 动作和重定向

将下载移动到已准备好的部件, 并单独发送动作。 HTTP 重新将状态返回到网络主机 。

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**检查修改**

检查下载错误,成功提交,303后URL更改.

### 链接、 过渡和返回

选择替换记录或添加到堆栈中。 Web 需要地址和浏览器返回, 本地需要复制密钥 。

`navigation_stack.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn navigation_stack(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let root = knob(cx, "navigation-stack", "start").to_owned();
    let stack_name = format!("storybook-nav:{root}");
    let next = on_press(|e| {
        NavigationStack::load(e.model, window, &stack_name, &root).push(e.model, "details");
    });
    let previous = on_press(|e| {
        NavigationStack::load(e.model, window, &stack_name, &root).pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, &stack_name, &root);
    stack.render(|screen| {
        if stack.can_pop() {
            view! {
                <Column gap={10.0}>
                    <Text text="Project Atlas"/>
                    <Button key={previous} action={previous} label="Back to"/>
                </Column>
            }
        } else {
            view! {
                <Column gap={10.0}>
                    <Text text={screen.route()}/>
                    <Input key={screen.key(1)} placeholder="Black before the passage"/>
                    <Button key={next} action={next} label="Opening details"/>
                </Column>
            }
        }
    })
}
```

**检查修改**

在替换后,故事中不应有中间屏幕.

[示例参考](/zh-hans/components/navigation-stack/)

## 验证结果

直接打开嵌套路由 URL。验证重定向、返回，以及刷新后的水合。

## FFCrate 支持的功能

文件路由和 NavigationStack 提供路由匹配和访问状态。React Router 的 loader 和 action 需要迁移到数据层和服务器。

[FFCrate 文档](/zh-hans/libraries/routing/) · [主要来源](https://reactrouter.com/start/modes)
