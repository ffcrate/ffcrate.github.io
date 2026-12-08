# בנו כרטיס למיקס

קחו מאותה רשומה בקטלוג את שם המיקס, התמונה והמפתח של הכרטיס. התאימו את התמונות לחלונות צרים ורחבים.

[סקירה מהירה](/he/guides/start/index.md)

## פתחו את הקטלוג {#data}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- components
```

Relay at Dusk מופיע באזור המומלץ ובקטלוג שמתחתיו. שניהם קוראים מ־`TRACKS`. כל רשומה כוללת שם, אמן, אווירה ותמונה של מיקס אחד.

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

## חתכו את התמונה למסגרת {#row}

תנו לתמונה מסגרת והגדירו `ImageFit::Cover`. התמונה תמלא את המסגרת בלי להתעוות, ולכן הקצוות שלה עשויים להיחתך. הגדירו `clip_children` במכל עם הפינות המעוגלות כדי שהתמונה תיחתך לפי צורתו. תנו לתמונה המומלצת שם נגיש. בכרטיס, שם המיקס כבר מופיע לצד התמונה.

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

## בנו את הכרטיס מרשומה אחת {#keys}

השתמשו במזהה המיקס כמפתח הכרטיס כדי שהכרטיס ישמור על זהותו כשכרטיסים סמוכים נעלמים. מרוחב של 630 נקודות לוגיות הכרטיסים מוצגים בשלוש עמודות שוות. בחלון צר יותר, בכל שורה מופיעים תמונה וכותרת זה לצד זה.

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

החליפו את הסדר של Glass Tide ו־Blue Hour ב־`TRACKS`. הריצו שוב ובדקו שלכל כותרת יש את התמונה הנכונה בשתי הפריסות. [פריסה ועיצוב](/he/guides/styling/)
