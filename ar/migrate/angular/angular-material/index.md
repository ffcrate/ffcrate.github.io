# المواد الخاملة/المادة / FFCrate

المكتبة؛ التغطية الجزئية

25,053 GitHub · Material and CDK stars at 2026-12-04. [مصدر المؤشر](https://github.com/angular/components)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `MatFormField, MatSelect, MatTable` | `Field, Select, ffcrate-table` |
| `Overlay, FocusMonitor, MatDialog` | فرق البوب/البؤرة، والديولوجيا، والركّز |

## انقل الوظيفة

وتشكل الأحشاء الحقول، والنفقات/الرحلات، والقائمة، والتنب، والزجاج الافتراضي. ffcrate-table و ffcrate-dnd- مداخل و كثافة عالية في طبقة الموضوع.

### مجال الاستمارة والاختيار والمائدة

حرك العلامة، والتلميح، والمرشّح، والاختيار، ووضع نموذج العمود، والأنواع على حدة.

`select.rs`

```rust
use ffcrate::{ActionKind, Node, Select, SelectOption, SelectState, hooks::Scope, view};

fn select(cx: &mut Scope<'_>) -> Node {
    let key = cx.action("lines");
    let options = [
        SelectOption::new(1, "Design"),
        SelectOption::new(2, "Research"),
        SelectOption::new(3, "Writing"),
    ];
    let picker = Select::new(key, cx.action("choose"), "Category", &options).searchable(true);
    // The picker routes every event kind to the same action ID.
    for kind in [
        ActionKind::Press,
        ActionKind::Change,
        ActionKind::ItemPress,
        ActionKind::Key,
    ] {
        cx.on("choose", kind, |e| {
            let mut state = SelectState::load(e.model, e.action.window, key);
            if picker.update(&mut state, e.action, e.commands) {
                state.store(e.model, e.action.window, key);
            }
        });
    }
    let state = SelectState::load(cx.model(), cx.window(), key);
    view! { <Select control={picker} state={&state}/> }
}
```

**التحقّق من التغييرات**

Select the option from the keyboard and check the error description.

[مرجع المثال](/ar/components/select/)

### شبكـة &quot; دي كي &quot; ، و &quot; 11 &quot; ، والتركيز

يستعاض عن منفذ البوابة بحدود طبقة والتركيز، وتنسيق الهروب والخلفية والعودة إلى الزناد.

`dialog.rs`

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

**التحقّق من التغييرات**

تحقق من التاب و الهروب وطبقتين ملتويتين

[مرجع المثال](/ar/components/dialog/)

## تحقّق من النتيجة

تحقق من التركيز والهرب من الطلاء، وبطاقات الوسم/الطيور، وسحب المصادقة على الرسوب عند تخزينها.

## ما يدعمه FFCrate

دي كيه لديه بدائيات لا رأس لها مع تفاصيلها الخاصة، وكل مزيج معقد هو قصة منفصلة.

[توثيق FFCrate](/ar/libraries/layers/) · [المصدر الرئيسي](https://material.angular.dev/)
