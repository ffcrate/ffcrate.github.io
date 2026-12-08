# 反应 ^ FFCrate

移植一个 JSX 页面，并用测试验证它的状态和导航行为。

## Migration examples

- [Build a searchable product list](/zh-hans/migrate/react/product-filter/index.md)

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `JSX, props, children` | `view!, Node` |
| `className, CSS, flex, grid` | `View, classes!, ColorRole` |
| `useState, setState` | `Scope::use_state, State::update` |
| `useReducer, dispatch` | `Scene::update` |
| `useMemo, selectors` | `use_derived, use_memo` |
| `useEffect, useLayoutEffect` | `Scope::use_effect, WindowCommand` |
| `useRef, forwardRef, useImperativeHandle` | `use_ref, ElementRef, ImperativeRef` |
| `createContext, useSyncExternalStore` | `Context<T>, StoreSignal` |
| `map, key` | `Node::children, Scope::child, GlobalId` |
| `value, onChange, onSubmit` | `Field, ActionKind::Change` |
| `React Router, Outlet, navigate` | `file_routes!, recognize, NavigationStack` |
| `Suspense, lazy, Error Boundary` | `Suspense in view!, Resource, Result` |
| `createPortal, Dialog` | `Portal, Layer, Dialog, GlobalId` |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### 组件属性与子元素

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```tsx
export function OrderRow({ title, urgent }: { title: string; urgent: boolean }) {
  return (
    <div style={{ display: "flex", alignItems: "center", gap: 8 }}>
      <span>{title}</span>
      {urgent && <span>Urgent</span>}
    </div>
  );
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

### 从 CSS 到视图和类

在视图上设置 flex 或 grid。将条件样式移入属性或工具类。显式实现页面依赖的选择器行为。

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**检查修改**

缩窄窗口。检查文字换行，以及控件获得焦点或禁用时的外观。

[示例参考](/zh-hans/libraries/layout/)

### 更新状态

Start at zero and render the count in the button. Update from the latest count on each press.

```tsx
import { useState } from "react";

export function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(n => n + 1)}>Count {count}</button>;
}
```

`click_count.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn counter(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0u32);
    let add = on_press(|e| count.update(e, |count| count + 1));
    view! { <Button action={add} label={format!("Count {}", count.get())}/> }
}
```

**检查修改**

Press twice quickly and verify Count 2.

### 操作与 reducer

将事件对应到类型化操作。在 `Scene::update` 中处理状态变化，或从中调用纯 reducer。

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**检查修改**

从相同初始状态分别测试 Add、Reset 和无关操作。

### 派生值与记忆化

构建节点时直接计算开销小的派生值。用 `use_memo` 缓存开销大的计算，并将所有变化的输入列为依赖项。

`use_memo.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

**检查修改**

保持搜索词不变并修改记录。筛选列表应反映更新后的记录。

[示例参考](/zh-hans/libraries/hooks/#api)

### 副作用与清理

在事件处理函数中发起由点击触发的请求。在 `use_effect` 中订阅并返回清理函数。通过宿主 API 测量布局。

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

打开、关闭并再次打开编辑器。挂载后应获得焦点，且不应遗留重复订阅。SSR 不应发送聚焦命令。

[示例参考](/zh-hans/libraries/hooks/#api)

### 引用与子组件命令

用 `use_ref` 保存可变值，用 `ElementRef` 操作已挂载的字段。通过 `ImperativeRef` 公开子组件操作。

`imperative.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{ElementRef, ImperativeRef, Scope},
    view,
};

struct EditorCommands {
    input: ElementRef,
}

#[component]
fn editor(cx: &mut Scope<'_>, output: &ImperativeRef<EditorCommands>) -> Node {
    let input = use_element_ref();
    use_imperative_handle(output, input, move || EditorCommands { input });
    view! { <Input reference={input} placeholder="Order" /> }
}

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let editor_ref = use_imperative_ref::<EditorCommands>();
    let focus = on_press(|event| {
        if let Some(editor) = editor_ref.current() {
            editor.input.focus(event.commands);
        }
    });
    let field = cx.child("editor", |cx| editor(cx, &editor_ref));
    view! {
        <View class="gap-2">
            {field}
            <Button action={focus} label="Focus editor" />
        </View>
    }
}
```

**检查修改**

在子组件挂载前后调用聚焦命令。移除子组件并确认句柄已清空。

[示例参考](/zh-hans/libraries/hooks/#api)

### 上下文与外部数据源

用 `Context<T>` 向后代共享值。对于变化的外部数据源，提供订阅、清理函数和客户端及服务器快照。

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**检查修改**

从组件外修改数据源。组件应显示新值并保留自身状态。

[示例参考](/zh-hans/libraries/hooks/#api)

### 条件子元素与列表键

在 Rust 中构建可选节点和列表。以记录 ID 作为行及其组件作用域的键。在同一窗口中将已挂载内容移到另一个父节点时使用 `GlobalId`。

**检查修改**

改变行的顺序。草稿和焦点应随所属记录移动。

### 受控字段与校验

将输入文本保存为草稿。单独解析出值并在保存前校验。即使输入有误时会禁用按钮，也要在提交处理函数中保留校验。

```tsx
import { useState } from "react";

export function Amount() {
  const [draft, setDraft] = useState("");
  const [saved, setSaved] = useState(0);
  const amount = Number(draft);
  const valid = /^\+?\d+$/.test(draft.trim()) && amount > 0 && amount <= 4_294_967_295;
  return (
    <form onSubmit={event => {
      event.preventDefault();
      if (valid) setSaved(amount);
    }}>
      <label>Quantity <input value={draft} onChange={event => setDraft(event.target.value)} /></label>
      {!valid && <p>Enter a positive integer</p>}
      <button disabled={!valid}>Save</button>
      <p>Saved {saved}</p>
    </form>
  );
}
```

`validation.rs`

```rust
use ffcrate::{ActionKind::*, Node, Semantic, component, hooks::Scope, view};

#[component]
fn amount(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(|| 0u32);
    let value = draft.get().trim().parse::<u32>().ok().filter(|n| *n > 0);
    let edit = on(Change, |e| draft.set(e, e.action.value.clone()));
    let submit = on([Press, Submit], |e| {
        if let Some(value) = value {
            saved.set(e, value);
        }
    });
    let error = if value.is_some() {
        ""
    } else {
        "Enter a positive integer"
    };
    view! {
        <Form action={submit}>
            <Field action={edit} label="Quantity" value={draft.get()} error={error}/>
            <Button action={submit} label="Save" enabled={value.is_some()} semantic={Semantic::Submit}/>
            <Text text={format!("Saved {}", saved.get())}/>
        </Form>
    }
}
```

**检查修改**

分别尝试空值、零、字母和 18。应当只保存 18。

### URL、布局与历史记录

保留公开 URL，并在匹配路由时解析参数。从文件生成路由表。将每次访问的草稿保存在对应的栈条目中，并在打开屏幕前检查访问权限。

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

直接打开 `/orders/1042/`。访问 `/orders/bad/` 并检查无效 ID 的提示。返回后确认之前的草稿仍然存在。

### 加载、错误与 SSR

Put the loading view in the Suspense fallback and read the resource in its child. Render request errors from the result. Handle lazy code loading separately from data loading.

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

测试延迟响应、成功和错误。查看初始服务器 HTML，并与水合后的界面对照。

### Portal 与对话框

定义浮层以及关闭后焦点返回的位置。编辑器在同一窗口内的行和对话框之间移动时，保持 `GlobalId` 不变。

`layers.rs`

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={9.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Move draft"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

**检查修改**

在编辑器中输入文字，将其移到对话框后关闭对话框。检查草稿和焦点。

[示例参考](/zh-hans/libraries/layers/)

252,721 GitHub星等为2026-12-04. [指标来源](https://github.com/react/react).

## 与 FFCrate 的比较

### 构成部分和目标平台

#### `React`

React在JavaScript和TypeScript中描述了组件. React DOM将树链接到浏览器.

[项目文档](https://react.dev/learn)

#### FFCrate

Macros视图! 从Rust组件中收集节点. General Scene可以在浏览器或本地窗口中打开,保存状态类型和行动.

[FFCrate 文档](/zh-hans/libraries/core/)

### 状态与副作用

#### `React`

反应存储本地的悬钩状态,效应会束缚承诺和卸载.

[项目文档](https://react.dev/reference/react/useEffect)

#### FFCrate

组件Scene支持状态和效果. Scene允许您通过更新,视图和模型来明确表达相同的行为,用于确定测试.

[FFCrate 文档](/zh-hans/libraries/hooks/)

### HTML 离线

#### `React`

React DOM 可以在服务端生成初始 HTML，再在浏览器中用 hydrateRoot 接入 React。

[项目文档](https://react.dev/reference/react-dom/server)

#### FFCrate

FFCrate 从 Rust 场景生成 HTML 并连接 Wasm 会话。Storybook 导出使用 Service Worker 离线重开公开页面。

[FFCrate 文档](/zh-hans/guides/web/)

## 记录原有行为

使用一个 URL 并带有下载、 格式和备份。 将 HTML 锁定在水分、 查询选项、 返回时的值和卸载请求 。

## 移植视图

将 JSX 组件转换为使用视图的函数 !. 单独使用 Scene::update 和 Scene::view 处理和渲染事件。 使用带有稳定键的组件Scene和钩子为本地状态服务 。

## 数据与宿主

随测试数据一起将可减少的选项转移至 Rust。 对于 DOM 集成、 符号和缓存, 请留下清晰的边框。 一个路由可以在已有服务器的级别上切换 。

## 比较两个版本

比较直接URL, Back, Tab 焦点, 格式错误, 查询取消, 和水合到相同的输入.

[React 页面迁移示例](/zh-hans/guides/migrate-react/)

[项目文档](https://react.dev/learn/add-react-to-an-existing-project)

## 库与工具

- [阴影/ 水](/zh-hans/migrate/react/shadcn/index.md)
- [轴线](/zh-hans/migrate/react/axios/index.md)
- [剧作家](/zh-hans/migrate/react/playwright/index.md)
- [材料UI](/zh-hans/migrate/react/mui/index.md)
- [Tailwind CSS](/zh-hans/migrate/react/tailwind/index.md)
- [Storybook](/zh-hans/migrate/react/storybook/index.md)
- [苏斯坦德](/zh-hans/migrate/react/zustand/index.md)
- [反应路由器](/zh-hans/migrate/react/react-router/index.md)
- [TanStack 查询](/zh-hans/migrate/react/tanstack-query/index.md)
- [反应钩形](/zh-hans/migrate/react/react-hook-form/index.md)
- [佐德 佐德 佐德 佐德](/zh-hans/migrate/react/zod/index.md)
- [动议](/zh-hans/migrate/react/motion/index.md)
- [GSAP](/zh-hans/migrate/react/gsap/index.md)
- [种子标签表](/zh-hans/migrate/react/tanstack-table/index.md)
- [阿波罗客户端](/zh-hans/migrate/react/apollo-client/index.md)
- [Radix 初级](/zh-hans/migrate/react/radix/index.md)
- [反应测试库](/zh-hans/migrate/react/react-testing-library/index.md)
- [Redux 工具箱/ RTK 查询](/zh-hans/migrate/react/redux-toolkit/index.md)
- [TanStack 虚拟](/zh-hans/migrate/react/tanstack-virtual/index.md)
