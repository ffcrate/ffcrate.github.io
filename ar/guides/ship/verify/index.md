# اختبر البحث والتنقّل والتشغيل

شغّل المشهد باستخدام Testkit، ثم اختبر الصوت وإدخال لوحة المفاتيح في التطبيق.

[التحقق من صحة السفن واستعراضها العام](/ar/guides/ship/index.md)

## أجري اختبارات السلوك {#run}

```sh
cargo test --locked --offline -p ffcrate-night-signal --test listening_flow
```

تبحث الاختبارات باسم الفنان وتحفظ مقطوعة، ثم تتحقّق من بقاء عبارة البحث بعد الرجوع. يتحقّق اختبار بحجم شاشة الهاتف من إمكانية الوصول إلى المشغّل. يرسل اختبار التشغيل ردّ حالة قديمًا بعد تبديل المقطع ويتأكّد من بقاء المقطع الجديد محدّدًا.

```rust tests/listening_flow.rs
#[test]
fn keeps_the_query_on_back_and_saves_the_correct_mix() {
    let mut app = host(Lesson::Playback, 850.0, 680.0);
    search(&mut app, "glass");
    press(&mut app, "Open Glass Tide");
    press(&mut app, "Save mix");
    press(&mut app, "Go back");
    let field = app
        .find(AccessibleRole::TextField, "Search tracks")
        .unwrap();
    assert_eq!(field.value, "glass");
    press(&mut app, "Saved");
    assert!(app.find(AccessibleRole::Button, "Open Glass Tide").is_ok());
    assert!(app.find(AccessibleRole::Button, "Open Blue Hour").is_err());
}
```

## استخدم لوحة المفاتيح {#keyboard}

في التطبيق المكتمل، استخدم Tab وEnter للوصول إلى `Search tracks`، وصفِّ القائمة وافتح مقطوعة واحفظها. اختر `Back` وتحقّق من بقاء عبارة البحث ووضوح موضع التركيز التالي. من `Saved`، انتقل بـ Tab إلى أزرار المشغّل. [جهاز اختبار](/ar/api/#ffcrate-testkit) · [إرشادات WCAG للوحة المفاتيح](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html)

## استمع على الجهاز المستهدف {#audio}

شغّل Relay at Dusk في تطبيق سطح المكتب أو معاينة المتصفح. تأكّد من بدء الصوت وتقدّم الوقت. أوقف التشغيل مؤقتًا وتأكّد من توقّف الصوت، ثم انتقل إلى المقطوعة التالية. بذلك تختبر المشهد وفك ترميز الصوت وإخراجه على الجهاز. [DevTools](/ar/libraries/devtools/)
