# Kotlin Multiplatform ⁇ FFCrate

راجع مجموعات المصدر المشتركة والخاصة بكل منصّة قبل نقل الواجهة المشتركة والإبقاء على خدمات المنصّات.

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `@Composable, expect/actual` | Node and trait with implementation |
| `stateIn, collectAsState, remember` | `use_sync_external_store, use_state` |
| `commonMain, platform modules, Koin` | `Cargo, Services, trait` |
| `ComponentContext, ChildStack` | سلسلة الملاحة والنطاق |
| `SQLDelight, Ktor, serialization` | ffcrate-db, HTTP port, DTO |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### مُتطوِّرات مشتركة بين الوحدتين الموحَّدة والمنبر

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```kotlin
import androidx.compose.foundation.layout.Row
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable

@Composable
fun OrderRow(title: String, urgent: Boolean) {
    Row {
        Text(title)
        if (urgent) Text("Urgent")
    }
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

**التحقّق من التغييرات**

Toggle the flag and keep the enclosing row identity unchanged.

### StateFlow and snapshot

يتحول المصدر إلى مدخلات المشهد، ويحتفظ بالقيمة الأولية، ويبدأ القواعد إذا كانت وحدة التفتيش المشتركة تعتمد عليها.

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**التحقّق من التغييرات**

Update the value before and immediately after mounting and comparison the final picture.

[مرجع المثال](/ar/libraries/hooks/#api)

### الطرائق والمراجع الإقليمية

:: وضع مجال مشترك في مكتبة Rust، وتنفيذ الخدمات في المستضيفين، وخدمة ملزمة في منطقة ما ينبغي أن تظل على قيد الحياة ما دامت شاشة أو تطبيقا.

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

**التحقّق من التغييرات**

Substitute one fixture service and check that the area of the adjacent window has not changed.

[مرجع المثال](/ar/libraries/hooks/#api)

### Decompose and Status of Records

تعطي كل سجل مفاتيحها الخاصة، وتسجل قيمها المخزنة، وتفضح الأحداث التي عفا عليها الزمن أثناء التدمير.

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

**التحقّق من التغييرات**

Return from the nested route, then restart the host with the restored model.

[مرجع المثال](/ar/libraries/routing/)

### SQL and transport

وفروا الكيماويات و المراسم حركوا مواقع الـ إس كي إل و عرض الأخطاء iOS و Android يمكن أن يستخدم مكيفات نقل مختلفة.

`sql.rs`

```rust
#[cfg(feature = "db")]
use ffcrate::db::{
    Connection, Error, Migration,
    query::{Column, Table},
};

#[cfg(feature = "db")]
const ORDERS: Table = Table::new("orders");
#[cfg(feature = "db")]
const ID: Column<i64> = ORDERS.column("id");
#[cfg(feature = "db")]
const TITLE: Column<String> = ORDERS.column("title");

#[cfg(feature = "db")]
fn import_order(db: &mut Connection, id: i64, title: &str) -> Result<(), Error> {
    db.migrate(&[Migration {
        version: 1,
        sql: "CREATE TABLE orders (id INTEGER PRIMARY KEY, title TEXT NOT NULL);",
    }])?;
    let update = ORDERS.update(ID.eq(id), [TITLE.set(title)]);
    let insert = ORDERS.insert([ID.set(id), TITLE.set(title)]);
    db.transaction(|db| {
        if db.apply(&update)? == 0 {
            db.apply(&insert)?;
        }
        Ok(())
    })
}

#[cfg(feature = "db")]
fn lookup(db: &mut Connection, id: i64) -> Result<Option<String>, Error> {
    let order_title = ORDERS.query().filter(ID.eq(id)).select(TITLE);
    Ok(db.fetch(&order_title)?.into_iter().next())
}
```

**التحقّق من التغييرات**

تحقق من اختبارات العقد وقيم العقد API بعد المعاملة.

513 19 جيت هوب - نجوم متعددة المزيجات في 2026-12-04. [مصدر المؤشر](https://github.com/JetBrains/compose-multiplatform)

## مقارنة مع FFCrate

### الفصل بين النظامين الموحد والمنبر

#### `Kotlin Multiplatform`

وتحتفظ شركة كوتلين المتعددة بمدونة مشتركة في عمليات التنفيذ المشتركة للمنابر في مجموعات مصادر منفصلة.

[توثيق المشروع](https://kotlinlang.org/docs/multiplatform/multiplatform-discover-project.html)

#### FFCrate

FFCrate يفصل بين Rust نموذج للمجالات والمضيفين من خلال عبوات كرغو، ومشهد واحد مجمّع في الموقعين الأصلي والويب، ولا تزال وظائف النظام في المكيفين.

[توثيق FFCrate](/ar/guides/project-structure/)

### سطح نظام UI

#### `Kotlin Multiplatform`

ويوفر نظام تجميعي متعدد الوسائط مرفقاً مشتركاً للاستعمالات المتبادلة وتكاملاً مع حاوية منصته.

[توثيق المشروع](https://www.jetbrains.com/compose-multiplatform/)

#### FFCrate

ويمكن أن يكون مركب FFCrate متصلا بالسطح الخاضع للمراقبة تدريجيا، وينقل المالك المدخلات، ويحتفظ موقع Rust بهوية العناصر والنموذج.

[توثيق FFCrate](/ar/api/#ffcrate-brownfield)

## سجّل السلوك الأصلي

تحذف المصفوفة المشتركة/المصفوفة الفعلية والمنبرات المعالَفة، وتجد حدود المكوِّنات المتعددة، والقاعدة، والزبائن الشبكية، والإطارات القابلة للتصدير.

## انقل الواجهة

تنفيذ مشهد مشترك واحد من مواقع Rust: وصلة بأهداف متنقلة وحواسيب مكتبية وشبكة على الشبكة حسب الاقتضاء، تحقق من قواعد تخطيط المجموعة بصورة منفصلة على مخططات المصفوفين.

## البيانات والمضيف

وفر بياناتك الحالية عن الرحله الخفيفه و URL اترك منطقك التجاري خلف واجهة محلية مؤقتة أو تهاجر وحدة مع نفس اختبارات العقد

## قارن النسختين

إجراء عينة واحدة على مضيفين متنقلين، والتحقق من الصادرات والإلغاء من الشيكات/العمليات التحويلية، والتحقق من عمليات الاسترداد والوصلات المباشرة على الشبكة.

[توثيق المشروع](https://kotlinlang.org/docs/multiplatform/multiplatform-discover-project.html)

## المكتبات والأدوات

- [Compose Multiplatform](/ar/migrate/kotlin-multiplatform/compose-multiplatform/index.md)
- [كاتب](/ar/migrate/kotlin-multiplatform/ktor/index.md)
- [Kotlin Coroutines / Flow](/ar/migrate/kotlin-multiplatform/kotlin-flow/index.md)
- [Coil](/ar/migrate/kotlin-multiplatform/coil/index.md)
- [كوين](/ar/migrate/kotlin-multiplatform/koin/index.md)
- [SQLDelight](/ar/migrate/kotlin-multiplatform/sqldelight/index.md)
- [Decompose](/ar/migrate/kotlin-multiplatform/decompose/index.md)
- [AndroidX Paging](/ar/migrate/kotlin-multiplatform/android-paging/index.md)
