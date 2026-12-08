# ContextMenu

افتح قائمة بجوار المؤشر وأبقِ القائمة الفرعية مفتوحة أثناء تحرّكه نحوها.

والمنابر هي macOS و Windows و Canvas/ Wasm.

[Storybook Controls](/playground/components/context-menu/) · [مثال على البناء](/playground/embed/components/context-menu/)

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

## مثال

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

## الطرائق

- `ContextMenu::new` (`Iterable<MenuItem>`) - البنود الرفيعة المستوى.
- `MenuItem::action / submenu` (`(Text, u64) / (Text, points)`) - أعمال مسرح أو مجموعة ملتهبة.
- `style` (`MenuStyle`) - Colors and geometry of the native menu.

### المجموعات والأفعال المستثمرة

Link القائمة إلى منطقة أو سجل.استخدم `MenuItem::submenu` لمجموعة الأوامر و `separator` لفصل بصري.في نموذج القائمة يفتح بالزر الأيمن من الماوس.

### تعليمات و لوحة المفاتيح

يحتفظ القائمة بديلاً مفتوحاً طالما أن المؤشر يتحرك إلى النقاط المودعة عن طريق الديغون.تحرك الرصاص التركيز، يقوم Enter بإجراء العمل، يغلق Escape القائمة.

[Rust API](/api/rust/ffcrate/struct.ContextMenu.html)
