# 二氧化 ⁇ → FFCrate

把 RSX 组件移植成 Rust 中的 JSX，并分别检查信号、路由匹配和服务端函数。

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `rsx!, Element, Props` | `view!, Node` |
| `Signal, use_signal, use_future` | `use_state, Worklet, Resource` |
| `Routable, Navigator, Outlet` | `file_routes!, render_layouts, NavigationStack` |
| `#[server]` | `Services, Scene::view` |
| `WebView, desktop menus` | `WindowSpec, Scene, AccessibleRole` |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### 从 RSX 到 Rust 中的 JSX

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```rust
use dioxus::prelude::*;

#[component]
fn OrderRow(title: String, urgent: bool) -> Element {
    rsx! {
        div {
            span { "{title}" }
            if urgent { span { "Urgent" } }
        }
    }
}
```

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**检查修改**

Toggle the flag and keep the enclosing row identity unchanged.

### 信号、副作用与请求

在事件处理函数中通过 `HookEvent` 更新 `State`。从处理函数或挂载副作用启动后台任务，再将结果送回发起请求的屏幕。

`use_state.rs`

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

**检查修改**

快速触发多次更新。在请求期间离开页面，确认响应没有更新其他页面。

[示例参考](/zh-hans/libraries/hooks/#api)

### 类型化路由参数与布局

保留原路径。用 `recognize` 匹配路由，在选择屏幕前将参数解析为 Rust 类型。还原嵌套布局，并在栈中保存每次访问的状态。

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

打开带有效 ID 的路由，再打开未知路径。返回并检查嵌套布局和草稿。

### 服务器函数与 SSR

把仅在服务器执行的逻辑留在 HTTP 接口后面。给场景注入服务，分别实现服务器渲染、浏览器请求和测试。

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

在两种客户端中分别对照成功响应和服务器错误。禁用 Wasm 后加载页面，检查初始 HTML。

[示例参考](/zh-hans/libraries/hooks/#api)

### 桌面窗口与原生渲染

列出依赖 WebView HTML 或 CSS 的页面，再用 FFCrate 视图重建它们。通过 `WindowSpec` 配置原生窗口，并在节点上设置无障碍角色。

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**检查修改**

在 macOS 和 Windows 上检查窗口缩放、焦点和显示缩放。

[示例参考](/zh-hans/libraries/desktop/)

40,016 GitHub恒星,位于2026-12-04. [指标来源](https://github.com/DioxusLabs/dioxus) (中文(简体) ).

## 与 FFCrate 的比较

### Rust 标记

#### `Dioxus`

Dioxus 用 RSX 描述组件树、用信号管理响应式状态。全栈工具可以暴露 Rust 服务端函数。

[项目文档](https://dioxuslabs.com/learn/0.7/)

#### FFCrate

FFCrate 在 view! 中使用 JSX 构建 Node 值。Scene 提供显式的 view 和 update 方法，ComponentScene 则运行带 Hook 的函数组件。

[FFCrate 文档](/zh-hans/libraries/macros/)

### 原生窗口

#### `Dioxus`

Dioxus桌面通过在System WebView中的网络渲染来构建桌面 UI.

[项目文档](https://dioxuslabs.com/learn/0.7/guides/platforms/desktop/)

#### FFCrate

FFCrate 添加了它的本土 Canvas 主机,窗口和OS命令. 浏览器 DOM 仍然是同一树的独立主机.

[FFCrate 文档](/zh-hans/libraries/desktop/)

## 记录原有行为

比较可变信号、 读接接、 corutine、 Document APIs 和服务器功能。 构建 Dioxus 路由器调用地图 。

## 移植视图

重写 RSX 以查看 ! 或 节点 。 将状态交给现场或钩子 FFCrate, 用于链接列表指定数据的密钥 。

## 数据与宿主

从客户端 API 中分离服务器功能. 留下一个共享的 Rust 域名. 为实际的 FFCrate 主机配置软件包并检查系统模块.

## 比较两个版本

检查路径的文件嵌入,移动节点后的焦点存储,第一个SSR框架和远程呼叫次数.

[项目文档](https://dioxuslabs.com/learn/0.7/)

## 库与工具

- [Tauri 命令/ Web View 网络视频](/zh-hans/migrate/dioxus/tauri/index.md)
- [剧作家](/zh-hans/migrate/dioxus/playwright/index.md)
- [维基月球](/zh-hans/migrate/dioxus/wgpu/index.md)
- [狄奥克斯·富尔斯塔克](/zh-hans/migrate/dioxus/dioxus-fullstack/index.md)
- [双子路由器](/zh-hans/migrate/dioxus/dioxus-router/index.md)
