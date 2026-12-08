# أنشئ بطاقة للمقطوعة

استخدم سجلًا واحدًا من المكتبة لعنوان المقطوعة وغلافها ومفتاح بطاقتها. اضبط عرض الأغلفة في النوافذ العريضة والضيّقة.

[استعراض البداية السريعة](/ar/guides/start/index.md)

## افتح المكتبة {#data}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- components
```

يظهر Relay at Dusk في البطاقة البارزة وفي المكتبة أسفلها. يقرأ القسمان من `TRACKS`. يحتوي كل سجل على عنوان المقطوعة والفنان والمزاج والغلاف.

```rust src/tracks.rs
pub(crate) const TRACKS: [Track; 3] = [
    Track {
        id: 1,
        slug: "relay",
        title: "Relay at Dusk",
        artist: "Signal Atlas",
        mood: Mood::Focus,
        seconds: 18,
        description: "Slow pulses from the edge of the desert.",
        art_description: "A radio telescope against a copper desert sunset",
    },
    Track {
        id: 2,
        slug: "glass",
        title: "Glass Tide",
        artist: "Low Current",
        mood: Mood::Unwind,
        seconds: 16,
        description: "Soft keys and a slow current for the end of the day.",
        art_description: "A green glass slab standing in still ocean water",
    },
    Track {
        id: 3,
        slug: "blue",
        title: "Blue Hour",
        artist: "Last Platform",
        mood: Mood::Focus,
        seconds: 20,
        description: "A steady arpeggio under the lights of an empty bridge.",
        art_description: "A blue footbridge lit by amber lamps in fog",
    },
];
```

## اقتصّ الغلاف {#row}

حدّد إطارًا للصورة واضبط `ImageFit::Cover`. تملأ الصورة الإطار من دون أن تتمدّد، وقد تُقصّ أطرافها. فعّل `clip_children` في الحاوية ذات الزوايا المستديرة كي يتبع القصّ شكلها. امنح الغلاف البارز اسمًا لقارئ الشاشة. في البطاقة الصغيرة يظهر عنوان المقطوعة بجوار الصورة.

```rust src/artwork.rs
pub(crate) fn cover(app: &NightSignal, track: &Track, height: f32, describe: bool) -> Node {
    let description = if describe { track.art_description } else { "" };
    view! {
        <View height={height} radius={11.0} background={TILE} clip_children>
            <Image src={app.asset(track, "jpg")} fit={ImageFit::Cover} height={height} accessible_name={description} />
        </View>
    }
}
```

## ابنِ البطاقة من سجل واحد {#keys}

استخدم معرّف المقطوعة مفتاحًا للبطاقة كي تبقى هويتها ثابتة عند اختفاء البطاقات المجاورة. عند عرض 630 نقطة منطقية أو أكثر، تظهر البطاقات في ثلاثة أعمدة متساوية. في النافذة الأضيق، يظهر في كل صف غلاف بجانب عنوانه.

```rust src/browse.rs
fn card(app: &NightSignal, track: &Track, wide: bool) -> Node {
    let key = 300 + track.id;
    let art = if wide {
        cover(app, track, 80.0, false)
    } else {
        view! { <Image class="rounded-xl" width={49.0} height={49.0}
        src={app.asset(track, "jpg")} fit={ImageFit::Cover} /> }
    };
    let artist = format!("{} · {}", track.artist, track.mood.label());
    let arrow = (app.lesson >= Lesson::Navigation).then(|| Glyph::Open.paint(SUBTLE));
    let metadata = view! {
        <Row class="items-center gap-1" flex={if wide { 0.0 } else { 1.0 }}>
            <View class="flex-1" gap={3.0}>
                <Text class="font-bold" text={track.title} font_size={15.0} color={PAPER} />
                <Text class="text-xs" text={artist} color={SUBTLE} />
            </View>
            {arrow}
        </Row>
    };
    let direction = if wide {
        Direction::Column
    } else {
        Direction::Row
    };
    let align = if wide { Align::Stretch } else { Align::Center };
    if app.lesson >= Lesson::Navigation {
        view! {
            <Pressable class="p-2 gap-2 justify-center ripple" key={key} action={DETAIL}
                action_item={track.id} accessible_name={format!("Open {}", track.title)}
                direction={direction} align={align} background={TILE} radius={11.0}>
                {art}
                {metadata}
            </Pressable>
        }
    } else {
        view! {
            <View class="p-2 gap-2" key={key} semantic={Semantic::ListItem}
                direction={direction} align={align} background={TILE} radius={11.0}>
                {art}
                {metadata}
            </View>
        }
    }
}
```

بدّل ترتيب Glass Tide وBlue Hour في `TRACKS`. أعد التشغيل وتأكّد من أن الغلاف يطابق العنوان في التخطيطين. [التخطيط والتنسيق](/ar/guides/styling/)
