# libadwaita ⁇ FFCrate

المكتبة؛ التغطية الجزئية

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `AdwPreferencesPage, AdwNavigationView, AlertDialog` | `View, NavigationStack, Dialog` |
| `AdwStyleManager, color-scheme` | ColorRole, Theme and Host Mode |

## انقل الوظيفة

:: صفات الأفضليات التحويلية، والملاحة المنقسمة، والدولة غير الساحلية، للضوابط المطبوعة، والرؤية التكيّفية، وإنقاذ التغيير الموضوعي المعتاد، واختصار لوحة المفاتيح.

### الأفرقة والحوارات

قم بتحويط الأبواب وحافظي على ترتيب لوحة المفاتيح، و لقياس حجم نافذة العمل.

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

تحقق من (ستينغز) و(إيسكاب) في تأكيد

[مرجع المثال](/ar/components/dialog/)

### المواضيع والأفضليات في النظام

التحويل إلى الكواكب وعلم السيرمنتات الحكومية - يطبق تفضيل النظام على المستوى المضيف، وتطبق الاختلافات المحلية على الشجرة.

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

غير الموضوع أثناء حوار مفتوح.

[مرجع المثال](/ar/libraries/theme/)

## تحقّق من النتيجة

تحقق من النافذة الضيقة والواسعة، وتعود من التفاصيل وتكنولوجيات المساعدة المركزة.

## ما يدعمه FFCrate

GNOME appearance and specific libadwaita widgets require own design or GTK preservation.

[توثيق FFCrate](/ar/libraries/controls/) · [المصدر الرئيسي](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/)
