# Web 宿主

生成语义化 HTML，通过 Rust/Wasm 会话处理输入，并离线访问公开路由。

平台-网易.

Rust 生成首屏 HTML，再根据后续操作计算 DOM 更新。水合时，浏览器接入已有 DOM 并保留匹配的节点键。

静态导出包含路由 HTML、Wasm、Web 应用清单和 Service Worker。打开 Web Storybook 可以查看实际导出。

## 快速开始

Rust wasm32-unknown-unknown · 根源的存储

```sh
./scripts/build-web-storybook.sh
./target/release/ffcrate-web-storybook serve target/storybook-web 127.0.0.1:4387
```

打开 /counter/ 在 localhost:4387. 页面输入 HTML 并连接 Rust/Wasm 以处理按钮。

## JSX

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

## 使用量

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let title = use_state(|| String::from("Design & review"));
    let change = on(ActionKind::Change, |e| {
        title.set(e, e.action.value.clone())
    });

    let page = view! { <Heading level={2} text={title.get().as_str()}/> };
    let html = Dom::new(&page).html();
    view! {
        <Column gap={8.0}>
            <Field key={change} action={change} label="Heading" value={title.get().as_str()}/>
            <Text wrap={true} text={html}/>
        </Column>
    }
}
```

## Rust API

### 雷德和帕奇

- [`Dom::html`](/api/rust/ffcrate/web/struct.Dom.html#method.html) - 他用木头建造HTML.
- [`Dom::patches`](/api/rust/ffcrate/web/struct.Dom.html#method.patches) 相对于先前的 DOM 计算变化.
- [`Session::hydrate`](/api/rust/ffcrate/web/struct.Session.html#method.hydrate) - 在客户端上拾取服务器侧HTML.
- [`Session::navigate`](/api/rust/ffcrate/web/struct.Session.html#method.navigate) 更改会话中的活动路由.

### HTML 和出口

- [`storybook::html`](/api/rust/ffcrate_web_storybook/fn.html.html) 为给定路径组成Storybook会话 shell.
- [`storybook::prerendered`](/api/rust/ffcrate_web_storybook/fn.prerendered.html)列出静态导出路线.

## 限制

- 服务员工需要 HTTPS 或 loopback. 静态出口提前包含已知路线. 对于服务器参数，请启动内置服务器 Storybook 或连接应用程序的服务器。
