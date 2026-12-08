# 固态路由器 FFCrate

· 部分报道

1,333 GitHub星等为2026-12-04. [指标来源](https://github.com/solidjs/solid-router).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Router, Route, useParams` | 文件_路由!,布局匹配和匹配::param |
| `useNavigate, query, action` | 资源、过渡和HTTP合同 |

## 移植步骤

比较 URL 模式、 参数和数据钩。 将数据与树构分开下载, 并根据路由键的更改来修正所依赖的请求 。

### 路线、参数和布局

保存动态段和倒置。 创建一个与需要保存草稿的页面分开的通用布局 。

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

直接打开URL,然后更改子路由.

### 查询和导航活动

使用路由密钥检查源的最新结果。 您可以取消旧请求, 但 UI 仍然检查 ID 。

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**检查修改**

在装货时返回.

## 验证结果

使用选项检查嵌入式过渡,取消之前的下载并直接SSA.

## FFCrate 支持的功能

精细的Grain资源跟踪和预装固态路由器有各自的语义学.

[FFCrate 文档](/zh-hans/libraries/routing/) · [主要来源](https://docs.solidjs.com/solid-router)
