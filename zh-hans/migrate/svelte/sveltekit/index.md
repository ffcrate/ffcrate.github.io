# SvelteKit — FFCrate (英语).

框架-部分覆盖

20,936 GitHub星等为2026-12-04. [指标来源](https://github.com/sveltejs/kit) ⁇ .

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `+page, +layout, +error` | 文件_路由!, 识别和后退 |
| `load, +page.server, actions` | HTTP 合同、 资源和客户端图像 |

## 移植步骤

删除+layout/+page,加载,动作和前置. 页面按 URL 移动,形成动作到服务器边界,布局状态到单个场景所有者.

### 文件、布局和错误

保存一般布局的设置和内容。 给服务器指定正确的 HTTP 状态和错误的内容 。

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

打开一个带有效且无效参数的直接链接.

### 装入、 形成动作和SSSR

将 SSR 下载和窗体处理器独立移动。在 UI 中,明确处理待决、错误和重复。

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

在没有JS的情况下检查表格,如果是产品的一部分,在下载Wasm后检查表格.

## 验证结果

比较没有JS和在SPA中的提交,校验错误,重定向状态,以及返回.

## FFCrate 支持的功能

SvelteKit 负载和服务器动作处理无法自动替换 。

[FFCrate 文档](/zh-hans/guides/web/) · [主要来源](https://svelte.dev/docs/kit/introduction)
