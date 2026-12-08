# افتح مقطوعة وعد إلى البحث

استخدم مكدّس التنقّل لحفظ حالة الشاشة، ومعرّف المقطوعة لمعرفة ما حُفظ منها.

[استعراض البداية السريعة](/ar/guides/start/index.md)

## جرّب الانتقال والرجوع {#run}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- navigation
```

ابحث عن `glass` وافتح Glass Tide واختر `Save`. استخدم `Back` وتحقّق من بقاء عبارة البحث. افتح `Saved` من علامات التبويب أسفل الهاتف أو من رأس النافذة العريضة. يفترض أن تجد Glass Tide في القائمة.

## ابنِ المسار من بيانات المقطوعة {#stack}

ترسل البطاقة معرّف المقطوعة. يبحث عنه المشهد في المكتبة ويضيف إلى المكدّس مسارًا مثل `track/glass`. يرسم `NavigationStack::render` الشاشة النشطة. يأخذ حقل البحث مفتاح نطاقه من عنصر شاشة المكتبة في المكدّس.

```rust src/lib.rs
fn stack(model: &Model, window: u64) -> NavigationStack {
    NavigationStack::load(model, window, "night-signal", "discover")
}

fn navigate(model: &mut Model, action: &Action, stack: &mut NavigationStack) -> bool {
    match action.id {
        DETAIL => {
            if let Some(track) = action.item.and_then(tracks::by_id) {
                stack.push(model, format!("track/{}", track.slug));
            }
        }
        LIBRARY if stack.current().route() != "saved" => {
            stack.push(model, "saved");
        }
        HOME => {
            stack.pop_to_root(model);
        }
        BACK => {
            stack.pop(model);
        }
        SAVE => {
            if let Some(track) = action.item.and_then(tracks::by_id) {
                let key = saved_key(action.window, track);
                let next = if model.get(&key) == "yes" { "" } else { "yes" };
                model.set(key, next);
            }
        }
        _ => return false,
    }
    true
}
```

## احفظ بحسب معرّف المقطوعة {#instance}

يمثّل مفتاح المكدّس زيارة واحدة للشاشة. احفظ علامة الحفظ في نموذج النافذة تحت معرّف المقطوعة كي تراها عند زيارتها مرة أخرى. يحتفظ المثال بالقائمة في الذاكرة. لاستعادتها عند بدء التشغيل، احفظ المعرّفات في ملف أو قاعدة بيانات. [الملاحة](/ar/libraries/routing/) · [التخزين](/ar/libraries/storage-options/)

## أزِل المقطوعة المحفوظة {#exercise}

افتح Glass Tide من `Saved` وأزِلها من القائمة. ارجع للتأكّد من أن القائمة فارغة، ثم اختر `Discover` وتحقّق من أن حقل البحث ما زال يحتوي على `glass`.
