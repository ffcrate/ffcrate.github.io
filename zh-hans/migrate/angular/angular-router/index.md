# 角路由器 FFCrate

· 部分报道

7,426,634 npm ^ @angular/router 2026-11-26 – 2026-12-02. [指标来源](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@angular/router) 互联网档案馆的存檔,存档日期2013-07-02.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Routes, :id, RouterOutlet` | `file_routes!, recognize, layout` |
| `canActivate, resolve, Router.navigate` | 明确核查、资源、过渡 |

## 移植步骤

移动 Route 树, 守护器, 解析器, 以及输出到键入路径和窗口/ 存储. 授权层在更新会话时应当知道已恢复的路径并处理导航 。

### 配置和嵌入式出口

移动段和顺序 404. 进程查询参数作为 URL 的一部分,类型路径参数.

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

直接打开所附的URL并检查布局.

### 警卫、解析器和定向

将权限和强制下载保存到准备完毕, 并将结果仅适用于活动路由实例 。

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

取消待定的过渡,并检查前场景是否幸存.

## 验证结果

请检查date=中的日期值 (帮助) CanDeactivate 查找窗体,嵌入 URL,重新装入 SSR,登录后重新定向.

## FFCrate 支持的功能

自动启动Angular Route模块和DI守护器在Rust中不执行.

[FFCrate 文档](/zh-hans/libraries/routing/) · [主要来源](https://angular.dev/guide/routing)
