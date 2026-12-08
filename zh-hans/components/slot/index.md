# Slot

替换当前子页面，同时保持外围布局和 Hook 挂载。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/slot/) · [内建实例](/playground/embed/components/slot/)

## JSX

```rust
use ffcrate::{GlobalId, Node, View, component, hooks::Scope, routing::Slot, view};

#[component]
fn example(cx: &mut Scope<'_>, route: &View, page: Node) -> Node {
    let id = GlobalId::new(cx.action("outlet"));
    Slot::new(id).render(cx.model(), route, (), page, |_, outlet| {
        view! { <Column gap={12.0}>
            <Text text="Accountability" bold={true}/>
            {outlet}
        </Column> }
    })
}
```

## 示例

```rust
use ffcrate::{GlobalId, Node, View, component, hooks::Scope, routing::Slot, view};

#[component]
fn route_slot(cx: &mut Scope<'_>) -> Node {
    let details = use_state(|| false);
    let switch = on_press(|e| details.update(e, |value| !value));
    let route = if *details.get() {
        "/details/"
    } else {
        "/overview/"
    };
    let view = View {
        window: cx.window(),
        route: route.into(),
    };
    let title = if *details.get() {
        "Project Atlas details"
    } else {
        "Project overview"
    };
    let page = view! { <Text text={title} bold/> };
    let shell_title = knob(cx, "slot", "label");
    let shell = Slot::new(GlobalId::new(45)).render(cx.model(), &view, (), page, |_, outlet| {
        view! {
            <Column gap={10.0}>
                <Text text={shell_title} bold/>
                <Input key={46} placeholder="Enter the note in the common panel."/>
                {outlet}
            </Column>
        }
    });
    view! {
        <Column gap={10.0}>
            {shell}
            <Button key={switch} action={switch} label="Change the screen"/>
        </Column>
    }
}
```

## 方法

- `Slot::new`(`GlobalId`)——窗内稳定常见的外壳ID.
- `render`(`model, view, inputs, page, layout`)——在一般布局容器中设置页面.
- `dispatch`(`model, action, commands, layout`)——将动作传送到贝壳钩区域.

### 一般包

将标题、菜单或编辑器放在 `outlet` 旁边。路由变化时传入新页面，为共享布局保留同一个 `GlobalId`。

### 更新限制

FFCrate 重复使用构建的涂层，直到它的输入和阅读模型的值相匹配。 如果一个活跃的菜单点影响涂层的外观，将其转移到`inputs` 在示例中输入标记并更换屏幕。

### 文件导航

将函数`layout`从`_layout.rs`出口，然后将转移 Slot 插入树上`Match::render_layouts`将目录中的表格插入。 在文件配置历史中，Summary 和 Detail 的交换器保存了两个目录的字符串、计算器和旋转。

[Rust API](/api/rust/ffcrate/routing/struct.Slot.html)
