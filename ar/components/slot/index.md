# Slot

استبدل الشاشة الفرعية مع إبقاء التخطيط المحيط وHooks مثبتة.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/slot/) · [مثال على البناء](/playground/embed/components/slot/)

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

## مثال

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

## الطرائق

- `Slot::new` (`GlobalId`) - Stable common shell ID in the window.
- `render` (`model, view, inputs, page, layout`) - حدد الصفحة في حاوية التصميم العامة.
- `dispatch` (`model, action, commands, layout`) - يحيل الإجراءات إلى منطقة خطاف القصف.

### الوسوم العامة

ضع العنوان أو القائمة أو المحرر بجانب `outlet`.مضي قدما صفحة جديدة عند تغيير المسار والحفاظ على نفس `GlobalId` للمنطقة المشتركة.

### حدود التحديث

FFCrate إعادة استخدام السترة المدمجة حتى يتم قراءتها من إدخالاتها وقيم النموذج.إذا كان نقطة القائمة النشطة تؤثر على مظهر السترة، ثم نقلها إلى `inputs`.في المثال، أدخل ملاحظة وتغيير الشاشة.

### الملفات الملاحة

تصدير الميزة `layout` من `_layout.rs` ووضع المرسلة Slot في الشجرة. `Match::render_layouts` يضع اللوحات على السجلات. في تاريخ ترتيب الملفات، يحتفظ التبديل ملخص وتفاصيل البلاستيك، والحساب، والدوائر من كلا السجلين.

[Rust API](/api/rust/ffcrate/routing/struct.Slot.html)
