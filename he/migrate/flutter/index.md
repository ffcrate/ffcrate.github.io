# FFCrate

הסבו תהליך המבוסס על Widgets והשוו פריסה, מיקוד ומצב נתיב לאפליקציית Flutter.

## Migration examples

- [Generate the next word pair](/he/migrate/flutter/word-pair/index.md)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `StatelessWidget, Widget build, child` | `view!, Node` |
| `BoxConstraints, Flexible, Expanded, GridView` | `View, Basis, flex, grid` |
| `StatefulWidget, setState, initState, dispose` | `Scope, use_state, use_effect` |
| `TextEditingController, FocusNode, Form` | `Field, ElementRef` |
| `ListView.builder, SliverList, ScrollController` | `ScrollView, FlashList, VirtualRows` |
| `Navigator.push, PopScope, go_router` | `NavigationStack, file_routes!, DeepLinks` |
| `FutureBuilder, StreamBuilder` | `Resource, Suspense, StoreSignal` |
| `MethodChannel, Semantics, plugin` | `Request, Reply, AccessibleRole` |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### קלט וילדים של וידג'טים

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```dart
import 'package:flutter/widgets.dart';

class OrderRow extends StatelessWidget {
  const OrderRow({super.key, required this.title, required this.urgent});
  final String title;
  final bool urgent;

  @override
  Widget build(BuildContext context) => Row(
    children: [Text(title), if (urgent) const Text('Urgent')],
  );
}
```

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**בדיקת השינויים**

Toggle the flag and keep the enclosing row identity unchanged.

### אילוצים, flex ו־grid

מדדו את הפריסות שהאפליקציה מסתמכת עליהן ב־Flutter. הגדירו מידה מרבית, גדילה, כיווץ וגלישה ב־`View` והשוו כיצד הילדים נכנסים.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**בדיקת השינויים**

השוו תווית ארוכה בתוך שורה ברוחב של 320 ושל 1024 פיקסלים לוגיים.

[תיעוד הדוגמה](/he/libraries/layout/)

### מצב רכיב וניקוי

שמרו מצב בתא בעל שם בעזרת `use_state`. הגדירו מינויים ב־`use_effect` והחזירו פעולת ניקוי למשאבים ש־Flutter היה משחרר ב־`dispose`.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**בדיקת השינויים**

פתחו שני מופעים. שנו ערך באחד וסגרו את שניהם. בדקו שהמצבים נפרדים וששני המינויים הוסרו.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### עריכת טקסט ומיקוד

שמרו את טיוטת הטקסט בנפרד מהערך השמור במודל. שלחו לשדה פקודות מיקוד ובחירה דרך `ElementRef`.

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**בדיקת השינויים**

העבירו מיקוד בלחצן, בחרו טקסט ונסו את פקודות העריכה של המארח.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### גלילה ורשימות ארוכות

בחרו מכולת גלילה ואסטרטגיה לגובה השורה. שמרו על הרשומה הנראית כשמוסיפים נתונים. העבירו במפורש כל התנהגות sliver שהמסך תלוי בה.

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**בדיקת השינויים**

טענו עוד דף, צאו מהרשימה וחזרו. בדקו שהרשימה שיחזרה את הרשומה ואת היסט הגלילה הנכונים.

[תיעוד הדוגמה](/he/components/virtual-rows/)

### ניווט ושחזור מצב

תנו מצב נפרד לכל רשומה במחסנית. טפלו במודל הניווט בחזרת המערכת, בטיוטות שלא נשמרו ובתוצאות ממסך שנסגר.

`routing.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

**בדיקת השינויים**

פתחו את אותו פריט פעמיים וערכו את שתי הטיוטות. סגרו את המסך העליון ובדקו שהראשון שומר על הטיוטה שלו.

[תיעוד הדוגמה](/he/libraries/routing/)

### תוצאות אסינכרוניות וזרמים

ייצגו במפורש המתנה לבקשה, הצלחה וכישלון. לזרם שינויים, ספקו תמונת מצב נוכחית ומינוי שהרכיב יכול לבטל.

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**בדיקת השינויים**

רנדרו טעינה, הצלחה ושגיאה. נווטו משם לפני קבלת התשובה ובדקו שהיא אינה מעדכנת את המסך הבא.

### תוספים ונגישות

פרטו את הבקשות, התשובות וההרשאות של כל תוסף. הגדירו שמות נגישים, תפקידים ופעולות בצומתי הסצנה ובדקו את גשר המארח במכשיר היעד.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**בדיקת השינויים**

דחו הרשאה ובדקו את הממשק שהתקבל. בעזרת קורא מסך מצאו והפעילו את הפקד המתאים.

181,582 GitHub כוכבים ב 2026-12-04. [מקור אינדיקטור](https://github.com/flutter/flutter)

## השוואה ל־FFCrate

### מסך ופלט

#### `Flutter`

Flutter בונה מסכים מ־Widgets ב־Dart. עצי האלמנטים ועצמי הרינדור מניעים את הפריסה והציור של Flutter.

[תיעוד הפרויקט](https://docs.flutter.dev/resources/architectural-overview)

#### FFCrate

‏FFCrate בונה עץ צמתים ב־Rust. המארחים המקומיים מציירים דרך Canvas. מארח הווב מרנדר HTML סמנטי ומעדכן DOM מ־Wasm.

[תיעוד FFCrate](/he/libraries/web/)

### עבודה עם הפלטפורמה

#### `Flutter`

התוסף Flutter משדר שיחות למארח באמצעות ערוצי פלטפורמה או FFI.

[תיעוד הפרויקט](https://docs.flutter.dev/platform-integration/platform-channels)

#### FFCrate

FFCrate מספק פלטפורמה Rust -APIs עבור קבצים, חלונות, מדיה ואירועים מערכת בגרף הראשון של Cargo.

[תיעוד FFCrate](/he/api/)

### שחזור מסך

#### `Flutter`

Flutter משתמש במפתחות ובמנגנוני שיקום כדי לאחסן את מדינת UI.

[תיעוד הפרויקט](https://docs.flutter.dev/platform-integration/android/restore-state-android)

#### FFCrate

בניווטStack FFCrate, לכל שיא יש מפתח משלו, טיוטה, היסטוריה קלט ומיקום גלילה.

[תיעוד FFCrate](/he/components/navigation-stack/)

## תעדו את ההתנהגות המקורית

בחר מסך עם StatefulWidget, רשימה, טופס ותוסף. Lock WidgetKey, שחזור ID, Navigator ו- Platform Channels.

## הסבת התצוגה

מבנה עומק () ל- Node, View, ו- Pressable. Leave a State in Scene/ComponentScene. Measure Limits, flex, Safe Zone, Semantics, and Focus on Every HostentScene.

## נתונים ומארח

כללים מ- Dart ולהעביר קלטות ותוצאות ל- Rust .Agree על בעל הנתונים ועל מנת להתאים פלטפורמה גבולות לפני הסרת שיטת Channel.

## השוו בין שתי הגרסאות

השווה את המסגרת הראשונה, לגלול וטקסט עם סולם הגופן המורחב, לחזור למסך ולשחזר את הטיוטה לאחר הפעלה מחדש.

[תיעוד הפרויקט](https://docs.flutter.dev/resources/architectural-overview)

## ספריות וכלים

- [Lottie](/he/migrate/flutter/lottie/index.md)
- [דיו דיו דיו דיו דיו](/he/migrate/flutter/dio/index.md)
- [Bloc / Flutter_blococ](/he/migrate/flutter/flutter-bloc/index.md)
- [FlutterFire / Firebase](/he/migrate/flutter/flutter-firebase/index.md)
- [Riverpod](/he/migrate/flutter/riverpod/index.md)
- [יצרן / Change Notifier](/he/migrate/flutter/flutter-provider/index.md)
- [flutter_hooks](/he/migrate/flutter/flutter-hooks/index.md)
- [Drift](/he/migrate/flutter/drift/index.md)
- [Freezed](/he/migrate/flutter/freezed/index.md)
- [permission_handler](/he/migrate/flutter/flutter-permission-handler/index.md)
- [RIVE](/he/migrate/flutter/rive/index.md)
- [פלוטר_test / אינטגרציה_test](/he/migrate/flutter/flutter-test/index.md)
- [go_router](/he/migrate/flutter/go-router/index.md)
- [shared_preferences](/he/migrate/flutter/shared-preferences/index.md)
- [video_player](/he/migrate/flutter/flutter-video/index.md)
