# 纳克斯特 — FFCrate

选择一条 Nuxt 路由，保留渲染模式、初始数据和 URL。

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `pages/[id].vue, NuxtLayout, useRoute` | `file_routes!, LayoutMatch, recognize` |
| `useAsyncData, refreshNuxtData` | 资源、请求顺序 |
| `server/api, runtimeConfig, routeRules` | HTTP API 和服务器配置 |
| `defineNuxtPlugin, useState, route middleware` | 服务、范围、行程政策 |
| `ClientOnly, payload, prerender` | DOM 会话, 初始模型, 倒置 |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### 页面、版式和参数

Keep the public route and pass the matched id into the page. Both views render the same heading from that parameter.

```vue
<script setup lang="ts">
const route = useRoute();
</script>

<template>
  <h1>Order {{ route.params.id }}</h1>
</template>
```

`route_title.rs`

```rust
fn order_page(id: &str) -> ffcrate::Node {
    ffcrate::view! { <Heading level={1} text={format!("Order {id}")}/> }
}
```

**检查修改**

Open /orders/42 with the route registered. Verify the heading Order 42 and separately check the host's missing-route response.

### AsyncData 和相关数据

确定关键参数、初始拍摄时刻和重复请求的行为。将当前操作的签名存储在屏幕模型中。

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

在请求完成之前更改设置, 然后等待两个答案 。

### 硝基和服务器数据

将内部环境变量留在服务器上, 将公开投影发送到 UI. 指定每个路由的状态, 页眉和正文 。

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

确保401和重定向匹配以及公共构建不包含服务器变量.

### 插件、状态和中件

将注射器传输到打入的 Rust 服务。 分离 SSR 的状态源。 在正确的主机和服务器上进行安全检查 。

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**检查修改**

在测试中替换API,并检查不同的证书.

[示例参考](/zh-hans/libraries/hooks/#api)

### 水力和前置

安装后只启动客户端功能。 使用浏览器将读取的相同语言和数据预先发布公共 URL 。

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

在Wasm禁用网络时检查相同的签名和直接转换.

[示例参考](/zh-hans/libraries/web/)

61,190 GitHub 星等为2026-12-04. [指标来源](https://github.com/nuxt/nuxt) ⁇ .

## 与 FFCrate 的比较

### HTML 和文件页面

#### `Nuxt`

Nuxt将页面,布局,和SSS的负载链接在一个单一的Vue生态系统中.

[项目文档](https://nuxt.com/docs)

#### FFCrate

FFCrate将输入的Rust路由链接到Scene,并为本地和Web生成相同的界面. HTML导出和水合可以提供给Web.

[FFCrate 文档](/zh-hans/guides/web/)

### 屏幕之间的过渡

#### `Nuxt`

Nuxt维持一个共同的布局,并通过它的可堆肥上传路由数据.

[项目文档](https://nuxt.com/docs/4.x/getting-started/data-fetching)

#### FFCrate

FFCrate在NavigationStack中存储了截图,并允许在干净的模型,靴子装填器和单个主机之间进行分离.

[FFCrate 文档](/zh-hans/libraries/routing/)

## 记录原有行为

写下页面,路由规则,Nitro端点,使用AsyncData,有效载荷,服务器重定向一个页面.

## 移植视图

匹配页面到 FFCrate 文件路由器。 给来自 FFCrate SSR 主机的 HTML 提供相同的来源, 并为 DOM/ Wasm 创建相同的主图像 。

## 数据与宿主

删除 Nuxt 服务器/ api 到旧的 HTTP 服务或合同, 保存缓存和信头。 分离浏览器和服务器状态, 更新数据和错误处理 。

## 比较两个版本

执行询问和不进行cookie,比较前置和客户端过渡,玩 stale 有效载荷和 TTL 过期.

[项目文档](https://nuxt.com/docs)

## 库与工具

- [Tailwind CSS](/zh-hans/migrate/nuxt/tailwind/index.md)
- [纳克斯特和硝基](/zh-hans/migrate/nuxt/nuxt/index.md)
- [维特](/zh-hans/migrate/nuxt/vitest/index.md)
- [皮尼亚](/zh-hans/migrate/nuxt/pinia/index.md)
- [Vue 路由器](/zh-hans/migrate/nuxt/vue-router/index.md)
- [第118号](/zh-hans/migrate/nuxt/vue-i18n/index.md)
