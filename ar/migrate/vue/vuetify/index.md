# Vuetify ⁇ FFCrate

المكتبة؛ التغطية الجزئية

[مصدر المؤشر](https://github.com/vuetifyjs/vuetify)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `v-container, v-row, v-col, useDisplay` | View, grid, ColorRole and viewport |
| `v-text-field, v-dialog, v-menu` | `Field, Dialog, Popup/Popover` |

## انقل الوظيفة

Recode theme roles and sizes, v-model to value and Action, v-data-table to ffcrate-table. Composite popover and menu reassemble with Layer and focus control.

### الظلم والمواضيع ونقطة الانفصال

نقل الأغطية و نقاط التفتيش عبر مكان العمل، يأخذون الشارات إلى أدوار ساكنة.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**التحقّق من التغييرات**

تحقق من التحول من عمود إلى عمودين وتغيير الموضوع.

[مرجع المثال](/ar/libraries/layout/)

### الحقول، والديولوجيا، ومينو

فتح الملاير والقيمة الميدانية تحددها الدولة وإنقاذ الملصقات الصريحة والمعوقين والهرب.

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

قارن التركيز وإغلاق مع النقرة على الخارج.

[مرجع المثال](/ar/components/dialog/)

## تحقّق من النتيجة

مقارنة الأخطاء الميدانية والملاحة الرئيسية والفرز والكثافة المستجيبة.

## ما يدعمه FFCrate

المولدات الميكانيكية والعناصر المحتوية على المواد تتصرف بشكل مختلف وتحتاج صورا لكل موضوع

[توثيق FFCrate](/ar/libraries/controls/) · [المصدر الرئيسي](https://vuetifyjs.com/en/)
