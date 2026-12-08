# Migrate from React

הסבו רשימה עם חיפוש מ־React והשוו את שני המסכים עם אותן רשומות ופעולות.

## תעדו מה הנתיב צריך לעשות {#start-with-the-route-behavior}

הריצו `ffcrate-agent migrate` כדי להציג את תלויות המקור וליצור פיילוט נפרד מה־JSX הנתמך. קראו את הדוח לפני הסבת המטפלים והשירותים המותאמים. [הגירה CLI](/he/migrate/tool/)

בחרו נתיב ותעדו את הכתובת, רכיב המקור, בקשת ה־API ונתיב החזרה. שמרו תשובות דוגמה לטעינה, תוצאות, רשימה ריקה ושגיאות. קבעו מתי ביקור חדש מתחיל עם מסנן ריק ומתי חזרה משחזרת את המסנן הקודם.

| רשומות רשומות | רשימת המסדר |
| --- | --- |
| כניסה כניסה | Open `/orders/` באמצעות קישור תפריט ישירות על ידי כתובת URL |
| נתונים נתונים | אותו הסכם ותיקון, כולל תגובה ריקה ושגיאה |
| מדינת המדינה | שמור את המסנן הנוכחי בעת החזרה מפרטי פרטים.פתח מקרה רשימה חדש עם מסנן ריק. |
| איחוד | Enter `summary`, פתח את המשחק היחיד וחזר. Check Keyboard, מיקוד ותוצאות ריקות. |
| רולט | שלח מסלול אחד למארח החדש עם נפילה לאפליקציית המקורית. |

שמרו בפיילוט על חוזה ה־API והאימות. בווב, הפנו רק את הכתובת הזאת למארח החדש. השאירו ל־React ול־FFCrate שורשים נפרדים. [הסבה הדרגתית ל־Next.js](https://nextjs.org/docs/app/guides/migrating/from-vite)

ב־React Native הריצו פיילוט נפרד או הטמיעו את הסצנה עם `ffcrate-brownfield::Embedded`. המארח מספק את משטח הציור ומעביר קלט ופקודות. בדקו מקלדת, מגע ומחזור חיים בשתי פלטפורמות היעד. [FFCrate Brownfield](/he/api/#ffcrate-brownfield)

## התאימו את ממשקי React {#map-the-code}

שמרו את השאילתה ואת הרשימה המקורית. חשבו את השורות הגלויות ואת הכמות בזמן הרינדור. [חשיבה ב React](https://react.dev/learn/thinking-in-react) · [ערכים נגזרים ב־React](https://react.dev/learn/you-might-not-need-an-effect)

| תגובה תגובה | FFCrate |
| --- | --- |
| JSX ואביזרים | כתבו `view!` ושימו ביטויי Rust בסוגריים מסולסלים. |
| `useState` ו־`useReducer` | שימוש בשימוש `let value = use_state(initializer)` in `#[component]` for a local value and `Scene::update` for transitions that belong to the screen. |
| `useMemo` ו־`useEffect` | Cache an expensive calculation with `let result = use_memo(dependencies, compute)`. Subscribe with a `use_effect(dependencies, setup)` statement and return cleanup. |
| `useContext` וחנויות חיצוניות | השתמשו ב־`Context<T>` בעץ, ב־`Services` למתאמים וב־`use_sync_external_store` לתמונות מצב של המאגר. |
| הפניות ו־`useImperativeHandle` | השתמשו ב־`use_ref` לנתונים משתנים, ב־`ElementRef` לפקודות צומת וב־`ImperativeRef` לממשק של רכיב ילד. |
| React Router,‏ Next.js ו־Expo Router | הדרו את טבלת הנתיבים עם `file_routes!`. שמרו מצב לכל ביקור ב־`NavigationStack`. הסבו בנפרד את טעינת הנתונים ואת הכניסה לחשבון. |
| `Suspense` ואחזור נתונים | Put the loading view in `<Suspense fallback={…}>` and call `resource.read()?` inside its child. Keep each reply tied to the resource for its request. |
| CSS,‏ Tailwind ותצוגות מקומיות | השתמשו במאפיינים מטופסים ובמחלקות שנבדקות בהידור. בדקו מיקוד וחיבור למערכת בכל מארח. |

השתמשו במזהה הרשומה לשורה ובמפתח נפרד לביקור במסך. מפתח הביקור קובע אם הטיוטה נפתחת שוב עם המופע הקיים כשחוזרים. [תגובה לשימור המדינה](https://react.dev/learn/preserving-and-resetting-state) · [FFCrate מצב ואפקטים](/he/guides/hooks/)

## פורט את מסנן ההזמנה

גרסת React מקבלת את רשומות ההזמנה ושומרת את השאילתה במצב הרכיב. כל שורה משתמשת במזהה הרשומה כמפתח.

```tsx
import { useState } from "react";

type Order = { id: number; title: string };

export function Orders({ orders }: { orders: Order[] }) {
  const [query, setQuery] = useState("");
  const needle = query.trim().toLowerCase();
  const visible = orders.filter(({ title }) => title.toLowerCase().includes(needle));

  return (
    <section>
      <label>
        Find orders
        <input value={query} onChange={(event) => setQuery(event.target.value)} />
      </label>
      <p>{visible.length} of {orders.length} orders</p>
      {visible.length === 0 ? (
        <p>No matching orders</p>
      ) : (
        <ul>{visible.map((order) => <li key={order.id}>{order.title}</li>)}</ul>
      )}
    </section>
  );
}
```

בגרסת Rust השדה שולח `ActionKind::Change`. `Scene::update` שומר את השאילתה ו־`Scene::view` מסנן את השורות. המפתח של השדה נשאר קבוע כשהערך משתנה.

```rust
use ffcrate::{
    Action, ActionKind, Model, Node, Scene, View, WindowCommand, WindowSpec,
    desktop::Application, view,
};

const QUERY: &str = "orders.query";
const QUERY_FIELD: u64 = 20;
const QUERY_CHANGED: u64 = 21;

struct Order {
    id: u64,
    title: &'static str,
}

const ORDERS: &[Order] = &[
    Order { id: 501, title: "Review the design" },
    Order { id: 502, title: "Check the draft" },
    Order { id: 503, title: "Prepare the summary" },
];

struct OrderList;

impl Scene for OrderList {
    fn view(&self, model: &Model, _: &View) -> Node {
        let query = model.get(QUERY);
        let needle = query.trim().to_lowercase();
        let visible: Vec<_> = ORDERS.iter()
            .filter(|order| order.title.to_lowercase().contains(&needle))
            .collect();
        let summary = format!("{} of {} orders", visible.len(), ORDERS.len());
        let rows = if visible.is_empty() {
            view! { <Text text="No matching orders" /> }
        } else {
            let items: Vec<_> = visible.into_iter().map(|order| {
                view! { <Text key={order.id} text={order.title} /> }
            }).collect();
            view! { <View gap={6.0}>{items}</View> }
        };

        view! {
            <View class="p-6 gap-3 bg-canvas">
                <Field key={QUERY_FIELD} action={QUERY_CHANGED} label="Find orders" value={query} />
                <Text text={summary}/>
                {rows}
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        if action.id == QUERY_CHANGED && action.kind == ActionKind::Change {
            model.set(QUERY, action.value.as_str());
        }
    }
}

fn main() -> Result<(), String> {
    Application::new(OrderList).run(WindowSpec::new("Orders", "orders", 480, 320))
}
```

דוגמת Rust במאגר רצה ב־macOS וב־Windows עם תכונות ברירת המחדל של Cargo. הריצו אותה ממאגר FFCrate.

```sh
cargo run --locked --offline --example order_filter
```

שאילתה ריקה מציגה את שלוש ההזמנות. הקלידו `summary` כדי למצוא את Prepare the summary ו־`123` כדי לראות את המצב הריק. אם כמה רשימות יכולות להיות פתוחות, שמרו את השאילתה לפי מפתח החלון והביקור. שימו אותה בכתובת אם קישור משותף צריך לשחזר אותה.

## בדוק את המסלול החדש לפני רולט

הריצו את שתי הגרסאות מול אותן תשובות. הקלידו, שמרו טיוטה, פתחו פרטים וחזרו באמצעות המקלדת. שחזרו צעדים בסצנה עם `ffcrate-testkit` ובדקו שמות ופעולות נגישים. חזרו על התהליך בחלון אמיתי. [FFCrate Testkit](/he/api/#ffcrate-testkit) · [בדוק את UI מה-CLI](/he/agents/#verify)

בווב, פתחו ישירות את כתובת ה־SSR. ודאו שתצוגת Wasm הראשונה משתמשת באותם נתונים ומפתחות כמו ה־HTML. בדקו טעינה מחדש, חזרה ופתיחת הנתיב ללא רשת. אם מקור האתר משתנה, בדקו בו את הכניסה ואת הטיוטות. [אינטרנט ויצוא סטטי](/he/guides/web/) · [תגובה hydration](https://react.dev/reference/react-dom/client/hydrateRoot)

במובייל בדקו מקלדת מערכת, בקשות הרשאה ופתיחה מקישור עומק. כללו את פעולת החזרה של Android. במחשב בדקו מיקוד, קיצורי מקלדת ופעולות חלון.

העבירו את הנתיב אחרי שכניסה ישירה והתהליך העיקרי עוברים בכל יעד. לפני שתאפשרו חזרה לגרסה קודמת, ודאו שהיא קוראת את הנתונים שהגרסה החדשה שמרה. [מבנה הפרויקט](/he/guides/project-structure/)
