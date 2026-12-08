# FFCrate

المكتبة؛ يمكن نقلها

2772 نجوم جيت هوب في 2026-12-04 [مصدر المؤشر](https://github.com/AppAndFlow/react-native-safe-area-context)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `SafeAreaProvider, useSafeAreaInsets` | `Scope::use_safe_area, SafeArea` |
| `initialWindowMetrics, metrics update` | `use_viewport, ViewportSnapshot` |

## انقل الوظيفة

ترجموا المزود و العواطف إلى صورة المنطقة الآمنة FFCrate

### حدود المنطقة الآمنة

تحققي من المكان الذي استهلك فيه الـ(أو أو) الحافة، أضف فقط ما تبقى من الغرز و رعايتك.

`use_safe_area.rs`

```rust
#[cfg(feature = "safe-area")]
fn inset_panel(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let insets = cx
        .use_safe_area()
        .unwrap_or(ffcrate::SafeArea::ZERO)
        .insets();
    let padding = ffcrate::Edges {
        top: insets.top() + 12.0,
        bottom: insets.bottom() + 12.0,
        left: insets.left() + 12.0,
        right: insets.right() + 12.0,
    };
    ffcrate::view! {
        <View class="bg-canvas" padding_edges={padding}>
            <Heading level={1} text="Orders" />
        </View>
    }
}
```

**التحقّق من التغييرات**

تحقق من المنطقة العلوية مع قطع و لا وجود لحادث مزدوج

[مرجع المثال](/ar/libraries/hooks/#api)

### الإطار الأول والتحوّل

قبل القياس الأول، استخدم التراجع المختار، وبعد التحول، التقط صورة متسقة إذا كان القرار يعتمد على الحجم والتوجه معاً.

`use_viewport.rs`

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn geometry_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = match cx.use_viewport() {
        Some(snapshot) => format!(
            "{} px · {:?} · revision {}",
            snapshot.dimensions.content().width(),
            snapshot.orientation.screen,
            snapshot.revision
        ),
        None => "Waiting for window measurement".to_owned(),
    };
    ffcrate::view! { <Text text={status} /> }
}
```

**التحقّق من التغييرات**

Compare cold entry, rotation, and system size change of text.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحقق من الإطار الأول، و الدوران، وقطع الشاشة، و لوحة المفاتيح، وقارن بشكل منفصل الطلقة إلى المضيف.

## ما يدعمه FFCrate

ويحدّد هذا الطلب توزيع الدوافع بين النظام وأفرقة الخبراء.

[توثيق FFCrate](/ar/api/#ffcrate-safe-area) · [المصدر الرئيسي](https://appandflow.github.io/react-native-safe-area-context/)
