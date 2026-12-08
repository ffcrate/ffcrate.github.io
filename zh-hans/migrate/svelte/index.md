# Svelte / SvelteKit → FFCrate 电源

移植 Svelte 的状态和派生值，并检查 SvelteKit 的路由、表单及加载行为。

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `$state, $derived, $effect` | `use_state, use_derived, use_effect` |
| `{#if}, {#each ... (id)}, {@render}` | 查看!,Node::children,工厂后裔 |
| `bind:value, onclick, component prop` | `Field, Change, HookEvent` |
| `writable, derived, setContext` | `StoreSignal, use_context` |
| `+page, +layout, load, form actions` | 文件_路由!, SSR, 服务器 API |
| `transition:, animate:flip` | `Motion, Hero, Presence` |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### 反应状态和导出

Pass the same box count to both views. The text is derived from that input.

```svelte
<script lang="ts">
  let { boxes }: { boxes: number } = $props();
  let pieces = $derived(boxes * 12);
</script>
<p>{pieces} pieces</p>
```

`pieces.rs`

```rust
fn pieces(boxes: u32) -> ffcrate::Node {
    ffcrate::view! { <Text text={format!("{} pieces", boxes * 12)}/> }
}
```

**检查修改**

Pass 6 and then 7 boxes. Check for 72 pieces and 84 pieces.

### 术语, 键入每个和片段

描述常规 Rust 的分支并保存每个元素的密钥。 当孩子需要后建时, 片段作为函数 。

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

插入并重新安排行,检查其当前文本和密钥.

### 绑定: 值和事件

将双向通信替换为模型和更改处理器的值。父更改应产生与用户输入相同的文本。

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

在程序重置后检查字段更新.

### 储存和背景

描述窗体和订阅周期。对词典区域使用上下文,对普通源使用外部存储。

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

两个消费者参见1修订版,远程消费者停止接收更新.

[示例参考](/zh-hans/libraries/hooks/#api)

### 装入、动作和路由

移动文件路由和 HTTP 状态。 Form action 离开服务器处理器, 并为客户端提供结果和错误合同 。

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

检查422之后的直接条目,回转和重复表单.

### 过渡和地方动画

解析外观的过渡, 姿势之间的移动, 并重新安排列表。 保存减少运动和可控持续时间的模式 。

`animation.rs`

```rust
use ffcrate::{Animate, ColorRole, Easing, Node, Transition, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let width = if *open.get() { 210.0 } else { 42.0 };
    let motion = Transition::new(Animate::Width, 260).easing(Easing::EaseInOut);

    view! {
        <Column align={ffcrate::Align::Start} gap={12.0}>
            <Spacer key={31} width={width} height={40.0} radius={8.0}
                    background_role={ColorRole::Accent} transition={motion}/>
            <Button key={toggle} action={toggle} label="Expand / collapse"/>
        </Column>
    }
}
```

**检查修改**

比较元素的快速展开,逆向和顺序.

[示例参考](/zh-hans/libraries/animation/)

90,200 GitHub → 2026-12-04. [指标来源](https://github.com/sveltejs/svelte) 图中的斯维尔特星.

## 与 FFCrate 的比较

### 局部反应

#### `Svelte / SvelteKit`

Svelte 用于状态、计算和组件效果。

[项目文档](https://svelte.dev/docs/svelte/what-are-runes)

#### FFCrate

FFCrate 提供 Rust - hooks 类型和景色模式,并有清晰的更新。同样的事件可以在 Testkit 和系统窗口中进行 。

[FFCrate 文档](/zh-hans/libraries/hooks/)

### 服务器输出

#### `Svelte / SvelteKit`

SvelteKit 链接布局,页面数据,以及SSR的路径.

[项目文档](https://svelte.dev/docs/kit/introduction)

#### FFCrate

FFCrate对HTML,DOM/Wasm和本土应用使用常见的Rust场景. Static网络导出包括离线启动.

[FFCrate 文档](/zh-hans/guides/web/)

## 记录原有行为

识别道具、片段和绑定物、美元/美元衍生物/美元效果、负载和页面动作。

## 移植视图

比较$状态到模型或 use_state,衍生为 use_memo,效果为 use_effect 。槽是节点输入,过渡是运动。

## 数据与宿主

离开 +page. server 并在旧服务器上创建动作。 将输入的数据传输到 SSR 和路由器。 还原本地形式语义和重定向策略 。

## 比较两个版本

请检查date=中的日期值 (帮助) 双子表单,错误跳过,焦点/关闭和HTML比在水合前.

[项目文档](https://svelte.dev/docs/kit/introduction)

## 库与工具

- [剧作家](/zh-hans/migrate/svelte/playwright/index.md)
- [Tailwind CSS](/zh-hans/migrate/svelte/tailwind/index.md)
- [维特](/zh-hans/migrate/svelte/vite/index.md)
- [GSAP](/zh-hans/migrate/svelte/gsap/index.md)
- [SvelteKit](/zh-hans/migrate/svelte/sveltekit/index.md)
- [维特](/zh-hans/migrate/svelte/vitest/index.md)
- [svelte-i18n](/zh-hans/migrate/svelte/svelte-i18n/index.md)
