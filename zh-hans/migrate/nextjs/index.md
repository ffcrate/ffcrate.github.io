# Next.js → FFCrate

移植一个 URL，确认哪些数据来自服务器、哪些操作在浏览器中执行。

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `app/page.tsx, [id], layout.tsx` | `file_routes!, recognize, render_layouts` |
| `Server / Client Components, hydration` | DOM 会话, 服务器图像 |
| `use server, route.ts, cookies` | HTTP 服务器合同和 UI 适配器 |
| `fetch cache, revalidateTag, router.refresh` | 显式缓存及失效规则 |
| `output: export, middleware, redirects` | FFCrate和HTTP路由的出口 |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### 页面文件、动态和版式

Keep the public route and pass the matched id into the page. Both views render the same heading from that parameter.

```tsx
export default async function OrderPage(
  { params }: { params: Promise<{ id: string }> },
) {
  const { id } = await params;
  return <h1>Order {id}</h1>;
}
```

`route_title.rs`

```rust
fn order_page(id: &str) -> ffcrate::Node {
    ffcrate::view! { <Heading level={1} text={format!("Order {id}")}/> }
}
```

**检查修改**

Open /orders/42 with the route registered. Verify the heading Order 42 and separately check the host's missing-route response.

### 安保部门改革、客户边界和水利

移动基于模型的 HTML 构建,并给客户端提供相同的公共快照. Customer events 运行于下载 Wasm 后.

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

比较JS之前和水合之后的标头和数据,包括屏蔽. .

[示例参考](/zh-hans/libraries/web/)

### 服务器动作和路由处理器

将服务器的突变,会话和授权留在服务器上,处理HTTP状态和应用错误,并安全地将图像转移给SSR.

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

检查 401, 403, 记录冲突并重开路线.

### 获取、修订和相关性

记录哪些键和事件会刷新服务器数据和浏览器视图。丢弃过期响应，显式使服务器缓存失效。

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

在录制后,只更新所希望的顺序,并测试一个迟到的反应.

### 静态、SPA和发布

分离静态内容、用户数据和代理。 请保存服务器服务方向和状态代码 。

**检查修改**

在您第一次访问后关闭网络, 只检查约定的公开页面.

[示例参考](/zh-hans/libraries/web/)

143,948 GitHub 星等为2026-12-04. [指标来源](https://github.com/vercel/next.js).

## 与 FFCrate 的比较

### HTML 和客户端场景

#### `Next.js`

Next.js将服务器和客户端组件结合到路线周围,并布局App Router.

[项目文档](https://nextjs.org/docs/app/getting-started/server-and-client-components)

#### FFCrate

FFCrate对服务器 HTML 和客户端 DOM 使用一个 Rust - 类型场景,同一屏幕可以在本地主机中以单独的 HTTP 适配器升起.

[FFCrate 文档](/zh-hans/guides/web/)

### 制作网络艺术作品

#### `Next.js`

Next.js支持静态路由导出和专有组装规则.

[项目文档](https://nextjs.org/docs/app/guides/static-exports)

#### FFCrate

FFCrate包装了静态路线,Wasm,资产和服务工人,对于一个简单的项目,它们可以在静态托管上进行托管.

[FFCrate 文档](/zh-hans/libraries/web/)

## 记录原有行为

发明 App/Pages 路由器、 RSC、 服务器动作、 cookie、 ISR 和中间软件。 为一个公共 URL 设置标题和 HTML 。

## 移植视图

通过服务器/代理运行选定的 URL 到 FFCrate SSR 页面 。 将共享的组件移动到 Scene。 状态第一个渲染是通过授权 Wasm 的同一合同获得的 。

## 数据与宿主

在服务器层中留下服务器动作,重新验证,会话处理,以及API密钥,明确预留,静态导出,以及个性化的数据边界.

## 比较两个版本

比较状态和标题,不使用JS直接打开的URL,水合,授权重定向,以及仅用于公共资源的离线模式.

[项目文档](https://nextjs.org/docs/app/guides/migrating)

## 库与工具

- [剧作家](/zh-hans/migrate/nextjs/playwright/index.md)
- [Tailwind CSS](/zh-hans/migrate/nextjs/tailwind/index.md)
- [反应路由器](/zh-hans/migrate/nextjs/react-router/index.md)
- [TanStack 查询](/zh-hans/migrate/nextjs/tanstack-query/index.md)
- [佐德 佐德 佐德 佐德](/zh-hans/migrate/nextjs/zod/index.md)
- [SWR](/zh-hans/migrate/nextjs/swr/index.md)
- [React 服务器组件/ 服务器动作](/zh-hans/migrate/nextjs/server-components/index.md)
- [Vercel 平台](/zh-hans/migrate/nextjs/vercel/index.md)
