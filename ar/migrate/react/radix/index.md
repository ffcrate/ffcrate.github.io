# FFCrate

المكتبة؛ التغطية الجزئية

19,779 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/radix-ui/primitives)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `open/onOpenChange, Portal, asChild` | `Dialog/Popover, Layer, GlobalId` |
| `FocusScope, onEscapeKeyDown, onPointerDownOutside` | تركيز الأوامر، قواعد الطبقات |

## انقل الوظيفة

:: إدارة عمليات الافتتاح، والمحفزات، والحاويات إلى &quot; ديالوغ &quot;/البوفر/البولتيب &quot; و &quot; لاير &quot;/Portal &quot; ، والتركيز على الخرائط، والاستقبال والإغلاق خارج المنطقة.

### الافتتاح والبوّابة الخاضعة للمراقبة

دع الدولة الافتتاحية تعود للوالد، وبدلاً من ملحق (أشلد) بهوية واضحة عن الزناد والبوّابة.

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

**التحقّق من التغييرات**

Transfer the editor to the gate and back,ving the value.

[مرجع المثال](/ar/libraries/layers/)

### لوحة مفاتيح، FocusScope و DismissableLayer

اكتبي ترتيب التركيز، وحجب الخلفية، وقواعد الإغلاق بالنقر من الخارج لكل طبقة.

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

تحقق من الهروب، تاب، اللمس، والعودة إلى التركيز على الزناد الأصلي.

[مرجع المثال](/ar/components/dialog/)

## تحقّق من النتيجة

تحقق من الهروب، وعودة التركيز، وتداخل الطبقات، ومس ونقل واحد من منظمة عالمية إلى بورتال.

## ما يدعمه FFCrate

وتختلف أنماط أجزاء عنصر FFCrate، ويتعين استبدال خصائص الطفل واختيارات راديكس.

[توثيق FFCrate](/ar/libraries/layers/) · [المصدر الرئيسي](https://www.radix-ui.com/primitives/docs/overview/introduction)
