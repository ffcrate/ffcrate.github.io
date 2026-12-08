# 固态JS → FFCrate

把信号及计算值移植为场景状态，并测试每次更新会影响哪些视图。

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `createSignal, createMemo` | `use_state, use_memo` |
| `Show, For, Index, props` | 视图 !, Rust 匹配和稳定键 |
| `createEffect, onCleanup, createRoot` | 范围:use_effect和清理 |
| `createResource, Suspense, ErrorBoundary` | Resource<Result<T, E>>, Suspense в view! |
| `Solid Router, useParams, useNavigate` | `file_routes!, recognize, NavigationStack` |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### 信号、备忘录和跟踪

Store the search input. Both views filter the same three items using a trimmed, case-insensitive query.

```tsx
import { createMemo, createSignal } from "solid-js";

export function Materials() {
  const [query, setQuery] = createSignal("");
  const items = ["Paper", "Ink", "Cardboard"];
  const matches = createMemo(() =>
    items.filter(item => item.toLowerCase().includes(query().trim().toLowerCase())));
  return <>
    <label>Search materials <input value={query()} onInput={e => setQuery(e.currentTarget.value)} /></label>
    <p>{matches().join(", ")}</p>
  </>;
}
```

`materials.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn materials(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let edit = on(ActionKind::Change, |e| query.set(e, e.action.value.clone()));
    let filter = query.get().trim().to_lowercase();
    let found = ["Paper", "Ink", "Cardboard"]
        .into_iter()
        .filter(|item| item.to_lowercase().contains(&filter))
        .collect::<Vec<_>>()
        .join(", ");
    view! {
        <View>
            <Field action={edit} label="Search materials" value={query.get()}/>
            <Text text={found}/>
        </View>
    }
}
```

**检查修改**

Type PA, then clear the field. Check the same matching items in both versions.

### 显示、 用于和 JSX

将记录绑定与索引绑定分开。在排序时,节点会跟随录制,因为密钥是取自模型的。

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

以开放编辑检查排序.

### 效果、 根缩放和清理

明确依赖关系,在承诺后登记影响,并将资源寿命与实例挂钩。

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**检查修改**

卸载和再入时,资源会完全打开一次.

[示例参考](/zh-hans/libraries/hooks/#api)

### 资源、悬浮和错误

Завершайте ресурс через Resolve. Укажите fallback в Suspense и прочитайте результат в дочернем узле.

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

在一页检查等待,准备和错误的回答.

### 导航和参数

保存每个外部地址和搜索参数值。对于孩子的布局,请保持上下文区域的稳定。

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

点击链接,复制URL,打开空白标签.

37,084 GitHub星等为2026-12-04. [指标来源](https://github.com/solidjs/solid).

## 与 FFCrate 的比较

### 订阅和计算

#### `SolidJS`

固态通过跟踪更新精细纹理,将效果绑定在读取信号上.

[项目文档](https://docs.solidjs.com/concepts/intro-to-reactivity)

#### FFCrate

FFCrate 允许您输入图片并订阅外部状态, 并且保留备忘中的计算。 当您从 DOM 移动到本地主机时, 部件合同保持不变 。

[FFCrate 文档](/zh-hans/libraries/hooks/)

### 延迟内容

#### `SolidJS`

固体使用资源,并悬浮在树上同步加载的部分.

[项目文档](https://docs.solidjs.com/reference/components/suspense)

#### FFCrate

在 FFCrate 中, Suspense 接受键入资源和暂停。 您可以从通常的 Rust - 场景逻辑中创建并解析等待 。

[FFCrate 文档](/zh-hans/libraries/hooks/)

## 记录原有行为

从数据中分离浏览器效果和DOM访问.

## 移植视图

以视图执行组件 !. 将组件Scene边界置于独立更新的区段周围,并使用明确的列表密钥 。

## 数据与宿主

命名快速装填器并传递已键入的悬时令牌 。 给线索一个计数符, 因为精细的策略不同 。

## 比较两个版本

重现资源参数的快速变化,取消,倒置和嵌入边界错误.

[项目文档](https://docs.solidjs.com/concepts/intro-to-reactivity)

## 库与工具

- [Tailwind CSS](/zh-hans/migrate/solidjs/tailwind/index.md)
- [维特](/zh-hans/migrate/solidjs/vite/index.md)
- [TanStack 查询](/zh-hans/migrate/solidjs/tanstack-query/index.md)
- [TanStack 虚拟](/zh-hans/migrate/solidjs/tanstack-virtual/index.md)
- [固体原生物](/zh-hans/migrate/solidjs/solid-primitives/index.md)
- [固态路由器](/zh-hans/migrate/solidjs/solid-router/index.md)
