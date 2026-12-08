# Vercel 平台 — FFCrate

服务 需要适配器

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `vercel.json, rewrites, output` | 静态出口和HTTP规则 |
| `Serverless Functions, Edge, env` | 服务器端点和配置 |

## 移植步骤

识别边缘/ 节点运行时间、 标题、 方向和公共资产路径。 静态导出可以基于静态托管, SSR 运行于您使用同一 URL 的服务 。

### 托管、静态和重定向

保存 Cononical 路径并重写为 SPA. SSR 处理器, 用于执行应用程序主机 。

`web.rs`

```rust
use ffcrate::{ActionKind, ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let title = use_state(|| String::from("Design & review"));
    let change = on(ActionKind::Change, |e| {
        title.set(e, e.action.value.clone())
    });

    let page = view! { <Heading level={2} text={title.get().as_str()}/> };
    let html = Dom::new(&page).html();
    view! {
        <Column gap={10.0}>
            <Field key={change} action={change} label="Heading" value={title.get().as_str()}/>
            {page}
            <Text wrap={true} text={html} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

**检查修改**

打开一个没有前一个过渡的深路.

[示例参考](/zh-hans/libraries/web/)

### 服务器功能和机密

在运行时间中保留只使用服务器的配置,并检查API的路由,而不管UI.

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

检查寒冷请求,确保客户出口没有秘密.

## 验证结果

检查倒转重写,正确内容-Type WASM,缓存控制,网络断开,以及直接链接.

## FFCrate 支持的功能

Vercel特异性SSSR/edge runtime API和ISR仍然留在现有的后端.

[FFCrate 文档](/zh-hans/guides/web/) · [主要来源](https://vercel.com/docs)
