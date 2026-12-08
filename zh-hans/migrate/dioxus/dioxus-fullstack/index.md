# 二氧化二氮 Fullstack → FFCrate

APIs 和标准需要适应器

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `#[server], server context, fullstack` | 输入的 HTTP 端口和服务器 |
| `SSR, hydration, server_cached` | DOM SSR和初步模型 |

## 移植步骤

将服务器Rust功能分开,通过通常的URL和DTO导出. Collect SSR FFCrate with the same 有效载荷,检查构建和客户端状态是否合规.

### 服务器函数和认证

移动 URL 和 body 合同, 保存授权和状态处理 。 一个接口允许您使用与 SSR 和客户端不同的适配器 。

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

检查没有会话和服务器的不可用性 。

### HTML、水合和数据

选择一个公开的初始快照和稳定的密钥。 在服务器上缓存, 限制查询区域或安全共享内容 。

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

比较 HTML,水合,以及两个不同的会话.

[示例参考](/zh-hans/libraries/web/)

## 验证结果

请检查access-date=中的日期值 (帮助) Cookie and 401, reconnection, direct URL 打开和水合不匹配.

## FFCrate 支持的功能

服务器_fn机制,自动序列化和Dioxus服务器钩子不导入.

[FFCrate 文档](/zh-hans/guides/web/) · [主要来源](https://dioxuslabs.com/learn/0.7/essentials/fullstack/)
