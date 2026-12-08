# AppLink

אמתו URI והעבירו אותו לאפליקציה הרשומה לפתוח אותו.

פלטפורמות: קישור לאינטרנט ו- macOS או Windows מטפל.

[Storybook Controls](/playground/components/app-link/) · [דוגמה:](/playground/embed/components/app-link/)

## JSX

```rust
use ffcrate::{DeepLink, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, link: &DeepLink) -> Node {
    view! { <AppLink link={link}><Text text="Return to the appendix"/></AppLink> }
}
```

## דוגמה

```rust
use ffcrate::{Align, BuiltinIcon, DeepLinks, GlobalId, IconSize, Node, component, hooks::Scope, view};

#[component]
fn app_link(cx: &mut Scope<'_>) -> Node {
    let stage = use_state(|| 0_u8);
    let open = on_press(|e| stage.set(e, 1));
    let confirm = on_press(|e| stage.set(e, 2));
    let cancel = on_press(|e| stage.set(e, 0));
    let links = DeepLinks::new("ffcrate-preview", "app", open).unwrap();
    let link = links.url("/session?state=verified").unwrap();
    let trigger = view! {
        <AppLink link={&link} key={open} action={open}>
            <Row align={Align::Center} gap={4.0}>
                <Text text="Open app"/>
                {BuiltinIcon::ExternalLink.render(IconSize::Xs)}
            </Row>
        </AppLink>
    };
    let content = match *stage.get() {
        1 => Some(view! {
            <Dialog id={GlobalId::new(36)} title="Open the application?" on_dismiss={cancel}>
                <Button key={confirm} action={confirm} label="Continued"/>
            </Dialog>
        }),
        2 => Some(view! { <Text text={format!("Received link {}", link.path())}/> }),
        _ => None,
    };
    view! {
        <View class="items-center gap-2">{trigger}{content}</View>
    }
}
```

## שיטות

- `DeepLinks::new` (`(scheme, authority, action)`) - יוצר את תצורה של מטפל URI.
- `DeepLinks::url` ( `&str → Option<DeepLink>`) - מהווה כתובת מדרכים ופרמטרים.
- `Node::app_link` ( `&DeepLink → Node`) - Outputs קישור לתכנית רשומה בדפדפן.

### חזרה מהדפדפן

הגדר את אותו מסגרת URI בחבילת היישום והמערכת.הדף הסופי של הכניסה יכול להסיר קישור חזרה.הדפדפן וה- OS מעבדים את הפתיחה של המעבד הרשום.

### קבלת הפרומטרים

`DeepLinks` בדוק את התוכנית, המנצל וכתובת הסינתזה.אחרי קבלת החזרה בדוק בנפרד את סימני הנתיב ואת פרמטרי הפגישה.לכנס, השווה `state` עם הערך שהיישום שמר בעת ההתחלה.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.app_link)
