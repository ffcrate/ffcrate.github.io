# NavigationStack

打开新页面，返回时恢复上一个页面的状态。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/navigation-stack/) · [内建实例](/playground/embed/components/navigation-stack/)

## JSX

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let back = on_press(|e| { NavigationStack::load(e.model, window, "report", "list").pop(e.model); });
    let pages = NavigationStack::load(cx.model(), window, "report", "list");
    pages.render(|screen| view! { <Column gap={10.0}>
        <Text text={screen.route()}/>
        <Button key={back} action={back} label="Back to" enabled={pages.can_pop()}/>
    </Column> })
}
```

## 示例

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn navigation_stack(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let root = knob(cx, "navigation-stack", "start").to_owned();
    let stack_name = format!("storybook-nav:{root}");
    let next = on_press(|e| {
        NavigationStack::load(e.model, window, &stack_name, &root).push(e.model, "details");
    });
    let previous = on_press(|e| {
        NavigationStack::load(e.model, window, &stack_name, &root).pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, &stack_name, &root);
    stack.render(|screen| {
        if stack.can_pop() {
            view! {
                <Column gap={10.0}>
                    <Text text="Project Atlas"/>
                    <Button key={previous} action={previous} label="Back to"/>
                </Column>
            }
        } else {
            view! {
                <Column gap={10.0}>
                    <Text text={screen.route()}/>
                    <Input key={screen.key(1)} placeholder="Black before the passage"/>
                    <Button key={next} action={next} label="Opening details"/>
                </Column>
            }
        }
    })
}
```

## 方法

- `load`(`(&Model, window, name, root route)`)——装入一个单独的窗口堆栈.
- `push / replace`(`(&mut Model and the route`)——创建屏幕的新实例.
- `pop / pop_to_root`(`&mut Model`)——返回保存的屏幕和删除的录音.
- `render`(`fn(&Screen) → Node`)——通过传输电路创建活动屏幕树.

### 访问状态

打开细节，创建第二个细节，然后返回`Screen::key` 每个访问的编辑器和扫描仪分别分配单独的密钥，即使路线相匹配。

### 手术与斯特克

`push` 添加一个副本，`pop` 返回前一个与其状态，`replace` 创建一个新的副本在同一个深度。 `pop_to_root` 删除顶部记录和它们的值. 为 URL 使用 Link 和文件路径。

[Rust API](/api/rust/ffcrate/struct.NavigationStack.html)
