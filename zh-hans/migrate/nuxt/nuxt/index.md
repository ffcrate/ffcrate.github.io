# 纳克斯特和硝基:FFCrate

框架-部分覆盖

61,190 GitHub → 2026-12-04. [指标来源](https://github.com/nuxt/nuxt) 图中的Nuxt星等.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `pages, layouts, route middleware` | 文件_路由!,布局匹配和访问验证 |
| `server/api, useFetch, runtimeConfig` | HTTP 服务和 SSR 数据 |

## 移植步骤

分页/放行、中间软件、服务器路线和有效载荷。将浏览器树分开移动。Nitro HTTP和服务器路线可以保存在稳定的API 后面。

### 页面、版式和中间软件

匹配动态段和倒置布局。 导航并按其原始边界授权请求 。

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

检查没有会话的直接登录,并在授权后重新加载.

### 硝基、负载和一般类型

只要有消费者,就省下硝酸盐。只给客户一个公开的配置和商定的状态响应。

`http_client.rs`

```rust
use std::{collections::BTreeMap, time::Duration};

struct Request {
    method: &'static str,
    path: String,
    headers: BTreeMap<&'static str, String>,
    body: Vec<u8>,
    timeout: Duration,
}

struct Response {
    status: u16,
    body: Vec<u8>,
}

#[derive(Debug, PartialEq, Eq)]
enum Error {
    Transport(String),
    Status(u16),
}

// Supply an OS or browser adapter with your request/response semantics.
trait Http {
    fn send(&self, request: Request) -> Result<Response, String>;
}

fn load_order(http: &dyn Http, id: u64, token: &str) -> Result<Vec<u8>, Error> {
    let response = http
        .send(Request {
            method: "GET",
            path: format!("/api/orders/{id}"),
            headers: BTreeMap::from([
                ("accept", "application/json".to_owned()),
                ("authorization", format!("Bearer {token}")),
            ]),
            body: Vec::new(),
            timeout: Duration::from_secs(8),
        })
        .map_err(Error::Transport)?;
    match response.status {
        200..=299 => Ok(response.body),
        status => Err(Error::Status(status)),
    }
}
```

**检查修改**

比较SSSR状态,身体和方向在新旧路径上.

## 验证结果

比较没有JS,SEO,重定向,TTL,前端历史的回答,以及动态路径的预应.

## FFCrate 支持的功能

FFCrate SSR和静态导出是可用的,Nitro中件和自动串行服务器状态不替换.

[FFCrate 文档](/zh-hans/guides/web/) · [主要来源](https://nuxt.com/docs)
