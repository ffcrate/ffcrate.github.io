# תהליכונים ומשימות

הריצו משימות בעובדי רקע בעלי שם והחזירו לסצנה התקדמות, תוצאה או ביטול.

macOS: Windows

רשמו תוכנית אצל המארח והפעילו אותה ממטפל. הסצנה מקבלת התקדמות או תוצאה כפעולה.

מארח המחשב מריץ עבודת רקע בתהליכונים מקומיים. Storybook לווב מריץ Wasm ב־Web Worker. ‏DevTools מציג לולאות שנרשמו.

## התחלה מהירה

macOS או Windows · מן השורש של המאגר

```sh
cargo run --locked --offline -p ffcrate-gallery
```

בחומרי רצועה, התחל שני זרמים.סובב את אלמנטים UI עד התקדמות מגיעה למגרש.

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let job = use_worklet(1);
    let progress = use_state(|| String::from("Ready to start"));
    let running = use_state(|| false);
    let start = on_press(|e| {
        running.set(e, true);
        progress.set(e, String::from("Starting…"));
        job.spawn(e);
        job.run(e, "4");
    });
    cx.on_worklet(&job, |e| {
        let kind = e.action.kind;
        if !e.action.value.is_empty() {
            progress.set(e, e.action.value.clone());
        }
        if kind != ActionKind::WorkletStarted && kind != ActionKind::WorkletProgress {
            running.set(e, false);
        }
    });
    let status = progress.get().as_str();

    view! {
        <Column gap={10.0}>
            <Text text={status} wrap={true}/>
            <Button key={start} action={start} label="Count items in the background" enabled={!*running.get()}/>
        </Column>
    }
}
```

## שימוש

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let job = use_worklet(1);
    let progress = use_state(|| String::from("Ready to start"));
    let running = use_state(|| false);
    let start = on_press(|e| {
        running.set(e, true);
        progress.set(e, String::from("Starting…"));
        job.spawn(e);
        job.run(e, "4");
    });
    cx.on_worklet(&job, |e| {
        let kind = e.action.kind;
        if !e.action.value.is_empty() {
            progress.set(e, e.action.value.clone());
        }
        if kind != ActionKind::WorkletStarted && kind != ActionKind::WorkletProgress {
            running.set(e, false);
        }
    });
    let status = progress.get().as_str();

    view! {
        <Column gap={6.0}>
            <Button key={start} action={start} label="Count items in the background" enabled={!*running.get()}/>
            <Text text={status} wrap={true}/>
        </Column>
    }
}
```

## Rust API

### מצד הבמה

- [`Scope::use_worklet`](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_worklet) מקשר את זרם הנקרא לדוגמה של הרכיב.
- [`Worklet`](/api/rust/ffcrate/hooks/struct.Worklet.html) שולח להתחיל, לבטל ולעצור פקודות.
- [`WorkletCommand`](/api/rust/ffcrate/enum.WorkletCommand.html) - פרוטוקול הפיקוד בין הבמה למארח.
- מעבדי [`Scope::on_worklet`](/api/rust/ffcrate/hooks/struct.Scope.html#method.on_worklet) מארחים אירועים בהקשר של מרכיב.

### משימות אחסון ותחזית

- [`Application::worklet`](/api/rust/ffcrate/desktop/struct.Application.html#method.worklet) - מתעד את המעבד עם מזהה התוכנית.
- [`WorkletContext`](/api/rust/ffcrate/desktop/struct.WorkletContext.html) הוא משדר התקדמות ומספק אות ביטול.
- [`Worker`](/api/rust/ffcrate/desktop/struct.Worker.html) מכוונן את עבודת הרקע המחזורית של המארח.

## הגבלות

- המעבד חייב לבדוק את סימן ההסרה ולסיים בין החלקים.היסטוריה של האינטרנט פועל את התוכניות שלה ב- Web Workers.
