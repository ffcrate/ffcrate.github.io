# رشّح المقطوعات حسب المزاج

أرسل المزاج المحدّد من زر مخصّص إلى المشهد واعرض المقطوعات المطابقة.

[استعراض البداية السريعة](/ar/guides/start/index.md)

## جرّب عامل التصفية {#run}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- actions
```

يعرض `Focus` مقطوعتي Relay at Dusk وBlue Hour، ويعرض `Unwind` مقطوعة Glass Tide. يعيد `All` البطاقات الثلاث. تبقى المقطوعة البارزة في مكانها.

## اجعل للأزرار معرّف إجراء مشتركًا {#dispatch}

يتولّى `<Pressable>` التفعيل والتحويم وتركيز لوحة المفاتيح. تحدّد الأصناف شكل الزر وأثر الضغط. تتبع الخاصية `selected` عامل التصفية الحالي، ويأتي اللونان من لوحة ألوان التطبيق. أعطِ الأزرار الثلاثة معرّف إجراء مشتركًا وقيمًا مختلفة لـ `action_item`. يستقبل المشهد `ActionKind::ItemPress` مع العنصر المحدّد.

```rust src/artwork.rs
pub(crate) fn chip(key: u64, action: u64, item: u64, name: &str, selected: bool) -> Node {
    let background = if selected { VIOLET } else { PANEL };
    let foreground = if selected { INK } else { PAPER };
    view! {
        <Pressable class="justify-center rounded-full ripple" key={key} action={action}
            action_item={item} accessible_name={name} selected={selected}
            height={36.0} padding_xy={(11.0, 0.0)} background={background}>
            <Text text={name} font_size={13.0} color={foreground} bold={selected} />
        </Pressable>
    }
}
```

## اعرض عدد العناصر المطابقة للقائمة {#derived}

خزّن المزاج المحدّد في نموذج النافذة. استدعِ `matching_tracks` أثناء بناء الواجهة ومرّر إليه المزاج. استخدم النتيجة نفسها للبطاقات والعدد في العنوان.

```rust src/lib.rs
fn mood_key(window: u64) -> String {
    format!("signal:{window}:mood")
}

fn mood(model: &Model, window: u64) -> Option<Mood> {
    match model.get(&mood_key(window)) {
        "focus" => Some(Mood::Focus),
        "unwind" => Some(Mood::Unwind),
        _ => None,
    }
}

fn set_mood(model: &mut Model, action: &Action) {
    let value = match action.item {
        Some(1) => "focus",
        Some(2) => "unwind",
        _ => "",
    };
    model.set(mood_key(action.window), value);
}

fn matching_tracks(mood: Option<Mood>, query: &str) -> impl Iterator<Item = &'static Track> {
    let query = query.trim().to_ascii_lowercase();
    TRACKS.iter().filter(move |track| {
        mood.is_none_or(|value| track.mood == value)
            && (track.title.to_ascii_lowercase().contains(&query)
                || track.artist.to_ascii_lowercase().contains(&query))
    })
}
```

جرّب فتح النافذة مع تحديد `Unwind`. اضبط القيمة الأولية في النموذج، أو غيّر القيمة الافتراضية في `mood` واحفظ قيمة صريحة للخيار `All`. عند البدء يجب أن تظهر بطاقة واحدة، وأن يعرض `All` البطاقات الثلاث.
