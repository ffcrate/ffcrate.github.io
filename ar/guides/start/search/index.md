# أضف البحث إلى المكتبة

خزّن عبارة البحث في حالة الشاشة وصفِّ المكتبة بحسب العبارة والمزاج المحدّد معًا.

[استعراض البداية السريعة](/ar/guides/start/index.md)

## ابحث بالعنوان أو الفنان {#run}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- search
```

اكتب `current` للعثور على Glass Tide باسم الفنان. اختر `Focus` مع إبقاء عبارة البحث. لن تظهر نتائج مطابقة. امسح العبارة لتظهر مقطوعتا Focus مرة أخرى.

## اقرأ عبارة البحث وحدّثها {#state}

Use the short `use_state` و `on` calls inside `#[component]`. The `query` binding gives this screen its state key. The field displays the current value. In the `Change` handler, use `HookEvent` to store the edited text. The next view reads that text and the selected mood before filtering the catalog.

```rust src/browse.rs
#[component]
fn search_field(cx: &mut Scope<'_>) -> (Node, String) {
    let query = use_state(String::new);
    let search = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let value = query.get().clone();
    let field = view! {
        <Input key={search} action={search} accessible_name="Search tracks"
            placeholder="Search tracks or artists" text={&value} background={PANEL}
            border={BORDER} color={PAPER} font_size={13.0} radius={10.0} />
    };
    (field, value)
}

pub(crate) fn dispatch(
    model: &mut Model,
    action: &Action,
    commands: &mut Vec<WindowCommand>,
    key: u64,
) -> bool {
    Scope::dispatch(model, action, commands, key, |cx| search_field(cx).0)
}
```

## استخدم المفتاح نفسه للرسم وتوجيه الأحداث {#scope}

مرّر مفتاح النطاق نفسه إلى `Scope::render` و`Scope::dispatch`. سيحدّث المعالج الخانة نفسها التي يقرأها الحقل. في الدرس التالي، يأتي المفتاح من عنصر مكدّس التنقّل ويبقى ثابتًا عند فتح مقطوعة والرجوع منها.

صفِّ السجلات الثلاثة عند بناء الواجهة. إذا كانت المكتبة أكبر، فقِس زمن التصفية قبل إضافة `use_memo`. [الدولة والآثار](/ar/guides/hooks/) · [جميع الـ Hooks](/ar/libraries/hooks/#api)

## أضف الوصف إلى البحث {#exercise}

أضف وصف المقطوعة إلى `matching_tracks`. ابحث عن `desert`. يفترض أن يظهر Relay at Dusk لأن الكلمة واردة في وصفه.
