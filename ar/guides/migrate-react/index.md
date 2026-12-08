# Migrate from React

انقل قائمة قابلة للبحث من React، ثم قارن الشاشتين بالسجلات والإجراءات نفسها.

## سجّل ما يجب على المسار فعله {#start-with-the-route-behavior}

شغّل `ffcrate-agent migrate` لسرد اعتماديات المشروع وإنشاء نموذج تجريبي مستقل من JSX المدعوم. اقرأ التقرير قبل نقل المعالجات والخدمات المكتوبة يدويًا. [Migration CLI](/ar/migrate/tool/)

اختر مسارًا وسجّل عنوانه والمكوّن الأصلي وطلب API وطريق الرجوع. جهّز ردودًا لاختبار التحميل والنتائج وعدم وجود نتائج والخطأ. حدّد متى تبدأ زيارة بفلتر فارغ ومتى يُستعاد الفلتر عند الرجوع.

| السجل | نموذج قائمة الطلبات |
| --- | --- |
| Entry | فتح `/orders/` من خلال وصلة قائمة الطعام مباشرة من قبل الاتحاد الثوري للقوات المسلحة |
| البيانات | نفس العقد والتجهيزات القائمة، بما في ذلك الرد الفارغ والخطأ |
| الدولة | أحتفظ بالمرشح الحالي عند العودة من التفاصيل افتح قائمة جديدة مع مرشح فارغ |
| التحقق | Enter `summary`افتحوا المباريات و العودة فقط تحققوا من لوحة المفاتيح و التركيز و النتائج الفارغة |
| بدء التشغيل | أرسل طريقاً واحداً إلى المضيف الجديد مع تراجع في التطبيق الأصلي |

أبقِ عقد API والمصادقة كما هو في النموذج التجريبي. على الويب، وجّه عنوان URL المختار فقط إلى المضيف الجديد. اجعل لكل من React وFFCrate جذرًا مستقلًا. [النقل التدريجي إلى Next.js](https://nextjs.org/docs/app/guides/migrating/from-vite)

في React Native، شغّل نموذجًا مستقلًا أو ضمّن المشهد باستخدام `ffcrate-brownfield::Embedded`. يوفّر المضيف سطح الرسم ويمرّر الإدخال والأوامر. اختبر لوحة المفاتيح واللمس ودورة الحياة على المنصّتين. [FFCrate Brownfield](/ar/api/#ffcrate-brownfield)

## اربط واجهات React بما يقابلها {#map-the-code}

خزّن عبارة البحث والقائمة الأصلية. احسب الصفوف الظاهرة وعددها من هذين المدخلين عند الرسم. [التفكير في رد الفعل](https://react.dev/learn/thinking-in-react) · [القيم المشتقّة في React](https://react.dev/learn/you-might-not-need-an-effect)

| رد الفعل | FFCrate |
| --- | --- |
| JSX and props | استخدم `view!` وضع تعبيرات Rust بين أقواس معقوفة. |
| `useState` و`useReducer` | الاستخدام `let value = use_state(initializer)` in `#[component]` for a local value and `Scene::update` for transitions that belong to the screen. |
| `useMemo` و`useEffect` | Cache an expensive calculation with `let result = use_memo(dependencies, compute)`. Subscribe with a `use_effect(dependencies, setup)` statement and return cleanup. |
| `useContext` والمخازن الخارجية | استخدم `Context<T>` في الشجرة، و`Services` للمكيّفات، و`use_sync_external_store` للقطات المخزن. |
| المراجع و`useImperativeHandle` | استخدم `use_ref` للبيانات القابلة للتغيير، و`ElementRef` لأوامر العقدة، و`ImperativeRef` لواجهة المكوّن الابن. |
| React Router وNext.js وExpo Router | جمّع جدول المسارات باستخدام `file_routes!`، وخزّن حالة كل زيارة في `NavigationStack`. انقل تحميل البيانات وتسجيل الدخول بصورة مستقلّة. |
| `Suspense` وجلب البيانات | Put the loading view in `<Suspense fallback={…}>` and call `resource.read()?` inside its child. Keep each reply tied to the resource for its request. |
| CSS وTailwind والواجهات الأصلية | استخدم خصائص محدّدة الأنواع وأصنافًا تُفحص عند البناء. اختبر التركيز والتكامل مع النظام على كل مضيف. |

استخدم معرّف السجل للصف ومفتاحًا مستقلًا لزيارة الشاشة. يحدّد مفتاح الزيارة ما إذا كانت المسودة تعود مع النسخة الموجودة عند الرجوع. [الحفاظ على الدولة](https://react.dev/learn/preserving-and-resetting-state) · [FFCrate الحالة والآثار](/ar/guides/hooks/)

## احفظوا جهاز تصفية الطلب

تستقبل نسخة React سجلات الطلبات وتحفظ عبارة البحث في حالة المكوّن. يستخدم كل صف معرّف السجل مفتاحًا له.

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

في نسخة Rust، يرسل الحقل `ActionKind::Change`. يخزّن `Scene::update` عبارة البحث ويصفّي `Scene::view` الصفوف. يظل مفتاح الحقل ثابتًا عند تغيّر القيمة.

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

يعمل مثال Rust في المستودع على macOS وWindows بإعدادات Cargo الافتراضية. شغّله من مستودع FFCrate.

```sh
cargo run --locked --offline --example order_filter
```

تعرض عبارة البحث الفارغة الطلبات الثلاثة. أدخل `summary` للعثور على Prepare the summary و`123` لرؤية النتيجة الفارغة. إذا أمكن فتح عدّة قوائم معًا، فخزّن العبارة بمفتاح النافذة والزيارة. ضعها في عنوان URL إذا كان الرابط المشترك يجب أن يستعيدها.

## التحقق من المسار الجديد قبل بدء التشغيل

شغّل النسختين بالردود نفسها. اكتب واحفظ مسودة وافتح التفاصيل وارجع بلوحة المفاتيح. استخدم `ffcrate-testkit` لإعادة خطوات المشهد وفحص الأسماء والإجراءات الميسّرة. كرّر المسار في نافذة فعلية. [FFCrate Testkit](/ar/api/#ffcrate-testkit) · [التحقق من صحة UI من CLI](/ar/agents/#verify)

على الويب، افتح عنوان SSR مباشرة وتحقّق من تطابق بيانات ومفاتيح أول واجهة Wasm مع HTML. جرّب إعادة التحميل والرجوع والمسار دون اتصال. إذا تغيّر أصل الموقع، فاختبر تسجيل الدخول والمسودات عليه. [الصادرات الثابتة على الشبكة العالمية](/ar/guides/web/) · [التهوية رد الفعل](https://react.dev/reference/react-dom/client/hydrateRoot)

على الهاتف، اختبر لوحة مفاتيح النظام وطلبات الأذونات والفتح من رابط عميق. اختبر إجراء الرجوع على Android. على سطح المكتب، اختبر التركيز والاختصارات وأوامر النافذة.

حوّل المسار بعد نجاح الدخول المباشر وسير العمل الأساسي على كل هدف. قبل إتاحة الرجوع إلى الإصدار السابق، تحقّق من أنه يقرأ البيانات التي خزّنها الإصدار الجديد. [بنية المشروع](/ar/guides/project-structure/)
