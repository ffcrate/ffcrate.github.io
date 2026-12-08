# סגנונות ונושאים

הגדירו ריווח וצבע במחלקות עזר שנבדקות בהידור והעבירו רוחב או מצב בחירה כמאפייני Rust.

## עקבו אחרי דוגמת המונה {#counter}

המונה מקבל את הערך ואת מזהה הפעולה. המחלקות קובעות ריווח וצבעי ערכה. שימו את הערך המעוצב ואת המזהה בסוגריים מסולסלים כדי לקבל אותם מ־Rust. [נסו את המונה](/playground/counter/)

```rust counter.rs
use ffcrate::{Node, view};

fn counter_view(count: u32, increment: u64) -> Node {
    let label = format!("Count {count}");
    view! {
        <View class="p-6 gap-4 bg-canvas">
            <Text class="text-2xl text-primary">{label}</Text>
            <Pressable class="p-3 bg-accent rounded-lg" action={increment}>
                <Text class="text-on-accent">Increment</Text>
            </Pressable>
        </View>
    }
}
```

Put plain text between `Text` או או `Heading` tags. Insert a value with `<Text>{label}</Text>`. Use a quoted Rust string in braces for characters such as emoji or the typographic ellipsis.

Inside a `View`, insert an optional node with `{child}` or a list or iterator with `{rows}`שימוש `{if error { <Text>Try again</Text> }}` for a conditional child. Interactive tags use their `action` as the key when you omit `key`. Give each control its own key when several controls share an action. If a class and a prop set the same property, the explicit prop wins.

שימוש בשימוש `sm:` ו `md:` for viewport thresholds. Mark a parent with `@container` and use `@sm:` on its children for a width threshold inside the parent. See the [Tailwind utility map](/he/migrate/react-native/tailwind-classes/) for supported classes and host differences.

## מסדר שורות או עמודה {#layout}

בחלון רחב Night Signal מסדר כרטיסים בשלוש עמודות שוות, ובטלפון התמונה והכותרת מופיעות זו לצד זו. הגדירו את המרווח במכל כדי שהמרחק בין כל רכיבי הילד יהיה אחיד. [אמנות ושיעור הפריסה](/he/guides/start/components/)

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

הגדירו ב־`View` כיוון, יישור בציר הניצב, גלישה וגודל התחלתי. השתמשו במאפיינים או במחלקות עזר. אם הפריסה משתנה ברוחב מסוים, קראו את מידות התצוגה במקום שבו מתקבלת ההחלטה. [תצוגה ופריסה](/he/libraries/layout/) · [Viewports](/he/libraries/hooks/#hook-window) · [צירים ב־CSS Flexbox](https://www.w3.org/TR/css-flexbox-1/#box-model)

## תן צבעים תפקיד {#theme}

השתמשו ב־`ColorRole` כשהצבע צריך לעקוב אחר ערכת הנושא. תנו ללוח ולרקע הדף תפקידים שונים, והשתמשו בצבע טקסט משני למצב שולי. תנו לסדרה בתרשים גוון קבוע אם היא צריכה להישאר באותו צבע בשתי הערכות. [נושאים](/he/libraries/theme/) · [Palette](/he/components/palette/)

## החל גרסה {#variants}

בחרו עיצוב למצב מסומן או מושבת לפי המודל. Night Signal משנה את צבע הכפתור הפעיל ומוסר לטכנולוגיה מסייעת שהוא מסומן. בשדה עם שגיאה, הציגו הודעה לצד הסימון החזותי. [סיקור](/he/guides/start/actions/)

## מבחן בגבולות {#check}

נסו כותרת ארוכה יותר בחלון צר. בשתי הערכות בדקו שהטקסט גולש, שהמיקוד גלוי ושאפשר לגעת בפקדים בנוחות. במעבר מונפש, שנו את היעד באמצע וחזרו על הבדיקה עם האפשרות להפחית תנועה. [אנימציה Animation](/he/libraries/animation/)
