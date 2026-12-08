# FFCrate

הסבו נתיב Shell ושמרו פרמטרים, פקודות והרשאות של הפלטפורמה.

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `ContentPage, Binding, ICommand` | `Node, Scope, Action` |
| `Shell.Current.GoToAsync, QueryProperty` | `NavigationStack, Router, DeepLinks` |
| `MauiProgram.Services, INotifyPropertyChanged` | שירותים, חנות חיצונית |
| `Handler, Essentials, OnResume` | `system requests, host lifecycle` |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### XAML, מחייב והוראות

Render the current count, increment with Add and return to zero with Reset. The actions mutate the count owned by this screen.

```xaml
<VerticalStackLayout xmlns="http://schemas.microsoft.com/dotnet/2021/maui">
  <Label Text="{Binding Count, StringFormat='Count {0}'}" />
  <Button Text="Add" Command="{Binding AddCommand}" />
  <Button Text="Reset" Command="{Binding ResetCommand}" />
</VerticalStackLayout>
```

`two_button_counter.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn counter_with_reset(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0u32);
    let add = on_press(|e| count.update(e, |count| count.saturating_add(1)));
    let reset = on_press(|e| count.set(e, 0));
    view! {
        <View>
            <Text text={format!("Count {}", count.get())}/>
            <Button action={add} label="Add"/>
            <Button action={reset} label="Reset"/>
        </View>
    }
}
```

**בדיקת השינויים**

Press Add twice, then Reset. The counter shows 2 and then 0.

### Shell, tabs and URIs

שמור את ההיסטוריה ואת הגדרות Shell. Tabs מיוצגים על ידי מדינת היישום ואת אזור הניווט שלה.

`route_params.rs`

```rust
use ffcrate::{Node, View, file_routes, routing, view};

// index.rs exports PAGE = "orders"; orders/[id].rs exports PAGE = "order".
file_routes!("examples/migration_routes", ROUTES, &'static str);

fn screen(view: &View) -> Node {
    let title = match routing::recognize(ROUTES, &view.route) {
        Some(route) => match route
            .param("id")
            .and_then(|id| id.parse::<u64>().ok())
            .filter(|id| *id > 0)
        {
            Some(id) => format!("Order {id}"),
            None if route.route.page == "orders" => "Orders".to_owned(),
            None => "Order not found".to_owned(),
        },
        None => "Page not found".to_owned(),
    };
    view! { <Heading level={1} text={title} /> }
}
```

**בדיקת השינויים**

פתח את URI ישירות וחוזר חזרה מהכרטיסיה.

### DI ודיווח על נכסים

הגדר את סוג הנמל ואת האזור של החיים, להפחית את ViewModel מתקשרת לסוגי Rust הרגילים. השתמש בתמונה יציבה כדי להירשם ל- ViewModel.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**בדיקת השינויים**

להחליף את השירות עם מבחן, לבדוק את החשיפה של החייב בשכבה.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### Handlers, הרשאות ומעגל החיים

להעביר רק את השיטות המשמשות את היישום. לסרב ולחזור מהרקע, לעשות מעברים נפרדים שאינם ניתנים לערעור.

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

בודקים את בקשת המבצע בשני מארחים וחוזרים מהגדרות המערכת.

23319 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/dotnet/maui)

## השוואה ל־FFCrate

### מצגת כללית

#### `.NET MAUI`

.NET MAUI משתמש ב- XAML/C# בקרות ומטפלים בפלטפורמה.

[תיעוד הפרויקט](https://learn.microsoft.com/en-us/dotnet/maui/what-is-maui)

#### FFCrate

FFCrate תומך JSX - כמו Rust סימון עבור Canvas ו DOM. Hosts להשתמש ב- API של מערכת, וחבילות Cargo נבחרים בהתאם ליכולות הרצויות.

[תיעוד FFCrate](/he/libraries/core/)

### אירועים ומערכת

#### `.NET MAUI`

MAUI Shell מחבר מעברים URIs, ערימה, כרטיסיות ופאנלים.

[תיעוד הפרויקט](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/shell/)

#### FFCrate

ניווט FFCrate מאחסן את מצב כל שיא המסלול.קישורים עמוקים עוברים דרך נתיב מתואם ויכולים לחכות למשתמש להיכנס.

[תיעוד FFCrate](/he/libraries/routing/)

## תעדו את ההתנהגות המקורית

להסיר את פריסת XAML, מטפלים, BindableProperty, Shell מסלולים ושירותים רשומים. בנפרד רשימה מטרות מותנות.

## הסבת התצוגה

העברת XAML ל- Node ולתפקידי סגנון. Commands to Action, מחייבת אביזרים מפורשים וצילומים, Shell לערימות.מערכת מתפקדת כדי לארח ממשקים.

## נתונים ומארח

השאירו חזרה .NET או ליישם את אותו חוזה HTTP.For Preferences/SecureStorage, לשתף מפתחות משותפים, מסד נתונים וסודות על ידי חתימה על כללי העדכון.

## השוו בין שתי הגרסאות

בדוק את הכניסה עם מקלדת, הפעלה משימה, התחדש, ערימה עומק על הגב ולהתקין את האפליקציה עם הגרסה הקודמת.

[תיעוד הפרויקט](https://learn.microsoft.com/en-us/dotnet/maui/what-is-maui)

## ספריות וכלים

- [SQLite](/he/migrate/maui/sqlite/index.md)
- [WinUI / Windows App SDK](/he/migrate/maui/winui/index.md)
- [SkiaSharp](/he/migrate/maui/skia-sharp/index.md)
- [sqlite-net-pcl](/he/migrate/maui/sqlite-net/index.md)
- [הקהילה Toolkit.Mvm / Maui](/he/migrate/maui/community-toolkit/index.md)
- [.NET MAUI Shell](/he/migrate/maui/maui-shell/index.md)
