# MahApps.Metro ⁇ FFCrate

المكتبة؛ التغطية الجزئية

9841 نجوم جيت هوب في 2026-12-04 [مصدر المؤشر](https://github.com/MahApps/MahApps.Metro)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `ThemeManager, Accent, DynamicResource` | الموضوع، كولورول، الفصول |
| `MetroWindow, FlyoutsControl, DialogCoordinator` | `TitleBar, Popup, Dialog` |

## انقل الوظيفة

نقل القاموس للموارد إلى الشلاء والأدوار، وكتابة مترو ويندو، وخيارات الكشافة، وخيارات الهاتف العادم، ثم نقلها إلى ويندو سبيك وطبقات.

### الموضوعات واللكنات والموارد

تحريك اللهجات والأدوار، والتحقق من اللامع والتناقض بغض النظر عن موضوع النظام.

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**التحقّق من التغييرات**

افتح نفس اللوحة في مواضيع خفية ومظلمة

[مرجع المثال](/ar/libraries/theme/)

### MetroWindow, Flyouts and Dialogs

تطابق نوافذ الكروم و ترتيب الطبقات بما في ذلك لوحة المفاتيح و الإقفال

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

تحقق من الحركة، وتعظيم وعودة التركيز من Dialog.

[مرجع المثال](/ar/components/dialog/)

## تحقّق من النتيجة

التحقق من تناقض الموضوع النشط، والنافذة مع إدارة شؤون الإعلام الأخرى، والانتقال إلى فلايت.

## ما يدعمه FFCrate

وسيتطلب التكييف البصري القائم على المنهاج والشكل الدقيق للضوابط.

[توثيق FFCrate](/ar/libraries/theme/) · [المصدر الرئيسي](https://github.com/MahApps/MahApps.Metro)
