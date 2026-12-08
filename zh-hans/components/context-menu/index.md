# ContextMenu

在指针旁打开菜单，指针移向子菜单时让子菜单保持打开。

平台为macOS,Windows和Canvas/Wasm.

[Storybook 控制器](/playground/components/context-menu/) · [内建实例](/playground/embed/components/context-menu/)

## JSX

```rust
use ffcrate::{ContextMenu, MenuItem, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    let export = on_press(|e| e.model.set("export", "csv"));
    let actions = ContextMenu::new([MenuItem::action("Download the CSV", export)]);
    view! { <Column context_menu={actions} class="p-4"><Text text="Report"/></Column> }
}
```

## 示例

```rust
use ffcrate::{ColorRole, ContextMenu, MenuItem, Node, component, hooks::Scope, view};

#[component]
fn context_menu(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| String::from("Select the format of download"));
    let csv = on_press(|e| {
        status.set(e, String::from("CSV format selected"))
    });
    let menu = ContextMenu::new([MenuItem::submenu("Export", [MenuItem::action("CSV", csv)])]);
    view! {
        <Column height={96.0} padding={13.0} gap={6.0} radius={8.0}
                background_role={ColorRole::AccentSoft} context_menu={menu}>
            <Text text="Right click on the report"/>
            <Text text={status.get().as_str()}/>
        </Column>
    }
}
```

## 方法

- `ContextMenu::new`(`Iterable<MenuItem>`)——顶级项目.
- `MenuItem::action / submenu`(`(Text, u64) / (Text, points)`)——场景或巢组的动作.
- `style`(`MenuStyle`)——本土菜单的颜色和几何.

### 组和投入行动

将菜单连接到区域或记录. 使用`MenuItem::submenu`为命令组和`separator`为视觉分区。 在示例中，菜单打开右按钮鼠标。

### 指示和键盘

菜单保持一个开放的替代，直到指标按序列移动到插入点。 射击器移动焦点，Enter 执行操作，Escape 关闭菜单。

[Rust API](/api/rust/ffcrate/struct.ContextMenu.html)
