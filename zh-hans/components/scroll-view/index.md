# ScrollView

滚动一组子节点，并在容器挂载期间保留位置。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/scroll-view/) · [内建实例](/playground/embed/components/scroll-view/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, entries: Vec<Node>) -> Node {
    let list = cx.action("entries");
    view! { <ScrollView key={list} height={220.0}>{entries}</ScrollView> }
}
```

## 示例

```rust
use ffcrate::{Node, hooks::Scope, view};

fn scroll_view(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=60)
        .map(|i| view! { <Text text={format!("Entry {i:02}")} height={25.0}/> })
        .collect();
    view! {
        <ScrollView class="p-2 bg-surface" key={10} height={159.0} gap={7.0}>
            {rows}
        </ScrollView>
    }
}
```

## 方法

- `key`(`u64`)——滚动区域标识符.
- `height / flex`(`f32`)——限制滚动窗口的大小.
- `on_scroll_end`(`u64`) —— ScrollEnd在本地渲染器中的动作,如果所有内容都符合,它可以在第一个渲染器上出现.

### 区域大小

设置`height`或分离`flex(1.0)`在容器中有限高度。 条纹可以有不同的高度和任何互动子节点。

### 旋转和重复的雷达

使用稳定`key`的旋转位置体验到场景更新，使用固定高度数百行 FlashList 或 VirtualRows。

### 感官屏幕上的插图

在 iOS 和 Android 文件中，将列表拖到插槽内，然后快速放下。 iOS 将内容拖到端口并顺利返回。 文件 Android 12+ 将内容伸到边界。

[Rust API](/api/rust/ffcrate/struct.Node.html#method.scroll_view)
