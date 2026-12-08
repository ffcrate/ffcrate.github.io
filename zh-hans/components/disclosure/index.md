# 披露

用带标签的控件展开或折叠内容区。

平台 - macOS,Windows,iOS,Android和网络.

[Storybook 控制器](/playground/components/disclosure/) · [内建实例](/playground/embed/components/disclosure/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, content: Node) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let panel = cx.action("panel");
    view! {
        <Disclosure key={toggle} panel={panel} action={toggle} label="Additional filters" open={*open.get()}>
            {content}
        </Disclosure>
    }
}
```

## 示例

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn disclosure(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|event| open.update(event, |value| !value));
    let panel = cx.action("panel");
    view! {
        <Disclosure key={toggle} panel={panel} action={toggle} label="More filters" open={*open.get()}>
            <Text text="Review the selected filters." wrap={true} />
        </Disclosure>
    }
}
```

## 方法

- `new`(`u64, u64, u64, label, content`)——标题和条键,动作,标题和内容.
- `open`(`bool`)——管理下的披露状态.
- `duration_ms`(`u32`)——披露,关闭和轮换的期限.
- `enabled`(`bool`)——管理用于行动的页眉的可用性.

### 披露和周转

内容高度和同一图标都是动画,重复的按压改变当前位置的方向,由于系统偏好减少移动,过渡立即完成.

### 现状和重点

交接稳定头键和条键. `open` 在关闭期间,内容状态得到维持,其元素停止焦点和动作.

### 手风琴

请给我一些。 `Accordion` 中的 `Disclosure` 由州主选择是否打开一个或多个区域。 对嵌入面板使用单独的密钥 。

[Rust API](/api/rust/ffcrate/struct.Disclosure.html)
