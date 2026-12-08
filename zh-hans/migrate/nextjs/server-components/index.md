# 反应服务器组件/ 服务器动作 FFCrate

APIs 和标准 需要添加

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Server Component, use client` | `DOM SSR, Model, hydration` |
| `Server Action, use server, revalidatePath` | 记录了终点和结果 |

## 移植步骤

分离 RSC 流, 重新验证标记, 以及变异从 UI 保存服务器动作到旧服务器 API 。 将页面移动到确定状态的 SSR 中, 用于 Wasm 。

### 服务器树和客户端岛

在 HTML 中将模型传送给公众. 客户端事件属于 Wasm 水合后,服务器代码仍然是服务器代码.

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

将没有JS的 HTML 与 Wasm 发布后的第一个值进行比较.

[示例参考](/zh-hans/libraries/web/)

### 变异和服务器边界

在服务器上留下授权和突变,只给浏览器允许的合同.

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

不带会话就发送录音,然后与当前的录音重复.

## 验证结果

在同一输入上检查身份 cookie, CSRF, 失败的动作状态和 HTML/客户端 。

## FFCrate 支持的功能

FFCrate SSR提供HTML,无法理解React Flight,Server Actions 线条协议,或ISR.

[FFCrate 文档](/zh-hans/guides/web/) · [主要来源](https://nextjs.org/docs/app/getting-started/server-and-client-components)
