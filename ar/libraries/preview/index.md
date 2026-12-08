# معاينة الأجهزة

اختبر التخطيط والإدخال والمناطق الآمنة في معاينة المتصفح بملفات macOS وWindows وiOS وAndroid.

منابر - ملامح شبكية macOS, Windows, iOS و Android.

تشغّل معاينة Wasm المشهد وترسمه على Canvas. يوفّر الملف المحدّد مساحة العرض وهوامش المنطقة الآمنة.

جرّب الأزرار والتمرير والنص والإيماءات في المتصفح. تحقّق من خدمات النظام والرسم الأصلي على الجهاز المستهدف.

## البدء السريع

Rust wasm32-unknown-unknown · من مستودع الجذر

```sh
./scripts/build-docs.sh
```

افتح /مشاهدة مسبقة/ على خادم الوثائق Select المشهد والملف الشخصي والتوجيه.يتم حساب منطقة المشهد من قبل الجهاز المختار.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_preview::{Device, Orientation};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let landscape = use_state(|| false);
    let rotate = on_press(|e| landscape.update(e, |value| !value));
    let orientation = if *landscape.get() {
        Orientation::Landscape
    } else {
        Orientation::Portrait
    };
    let viewport = Device::Ios.viewport(orientation);
    let work = viewport.content();
    let size = format!("iOS: {} × {} px", viewport.size.width, viewport.size.height);
    let area = format!("Content area: {} × {} px", work.width, work.height);

    view! {
        <Column gap={8.0}>
            <Text text={size} bold={true}/>
            <Text text={area}/>
            <Button key={rotate} action={rotate} label="Change orientation"/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_preview::{Device, Orientation};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let landscape = use_state(|| false);
    let rotate = on_press(|e| landscape.update(e, |value| !value));
    let orientation = if *landscape.get() {
        Orientation::Landscape
    } else {
        Orientation::Portrait
    };
    let viewport = Device::Ios.viewport(orientation);
    let work = viewport.content();
    let size = format!("iOS: {} × {} px", viewport.size.width, viewport.size.height);
    let area = format!("Content area: {} × {} px", work.width, work.height);

    view! { <Button key={rotate} action={rotate} label={area}/> }
}
```

## Rust API

### الملفات

- [`Device`](/api/rust/ffcrate_preview/enum.Device.html) Platform Profiles and Canvas Free Area.
- [`Orientation`](/api/rust/ffcrate_preview/enum.Orientation.html) - Portrait and landscape placement.
- [`Viewport::content`](/api/rust/ffcrate_preview/struct.Viewport.html#method.content) Calculates the workspace taking into account the safe area.

### المضيف والأحداث

- [`Preview::paint`](/api/rust/ffcrate_preview/struct.Preview.html#method.paint) Drawing and application of effects after installation.
- [`Preview::dispatch`](/api/rust/ffcrate_preview/struct.Preview.html#method.dispatch) Transfer of user and platform events.
- [`Preview::configure`](/api/rust/ffcrate_preview/struct.Preview.html#method.configure) Update the profile, theme and movement preferences.

## القيود

- Canvas رسم شجرة FFCrate في الهندسة المعمارية للملف الشخصي المختار.يتم التحقق من الحوارات النظامية وسلوك أجهزة الاستشعار ودقة الخط النظام في نظام التشغيل المستهدف.
