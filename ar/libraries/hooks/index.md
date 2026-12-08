# الخطافات

احتفظ بحالة المكوّن وشغّل التأثيرات واقرأ السياق واشترك في مخازن خارجية داخل المشهد.

المنصات - macOS · Windows :: الشبكة العالمية.

يحدّد `ComponentScene` و`Scope` الحالة من النافذة ومفتاح المكوّن واسم الخانة. يعيد `use_memo` الحساب عند تغيّر الاعتماديات.

تعمل التأثيرات بعد تثبيت تغييرات الواجهة. مرّر إلى `use_sync_external_store` لقطة خادم لاستخدامها في SSR ودالة اشتراك للمكوّن المثبّت.

## البدء السريع

macOS أو Windows · من جذور المستودع

```sh
cargo run --locked --offline -p ffcrate --example counter
```

في تاريخ Hooks يمكنك أيضًا التحقق من السياق والروابط الضرورية والتخزين الخارجي.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let items = use_state(|| 120_u32);
    let add = on_press(|e| items.update(e, |n| n.saturating_add(40)));
    let total = *items.get();
    let groups = use_memo(total, || total / 40);
    let status = format!("{total} items · {groups} groups");

    view! {
        <Column gap={10.0}>
            <Text text={status}/>
            <Button key={add} action={add} label="Add 40 items"/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let items = use_state(|| 120_u32);
    let add = on_press(|e| items.update(e, |n| n.saturating_add(40)));
    let total = *items.get();
    let groups = use_memo(total, || total / 40);
    let status = format!("{total} items · {groups} groups");

    view! { <Button key={add} action={add} label={status}/> }
}
```

## مرجع الخطّافات

ابدأ بالصيغ المختصرة داخل `#[component]`. اربط القيم والإجراءات باستخدام `let name = hook(...)` في المستوى الأعلى. يحدد اسم المتغير المفتاح. اكتب `use_effect` و`use_imperative_handle` و`use_debug_value` كعبارات في المستوى الأعلى. لكل تأثير ومقبض أوامر خانة خاصة بموضع استدعائه. استخدم أساليب `cx` المسمّاة في الدوال المساعدة أو لتثبيت مفاتيح عناصر حلقة، أو عندما يلزم الاحتفاظ بالمفتاح بعد إعادة التسمية أو مشاركته بين الاستدعاءات. ثبّت المكوّن الجذري باستخدام `ComponentScene::new(1, component)`.

### الحالة والقيم المحسوبة

#### `use_state`

احتفظ بقيمة تخص نسخة المكوّن الحالية، مثل عدّاد أو مسوّدة.

مرّر دالة تهيئة واقرأ القيمة باستخدام `get`. استخدم `update` في معالج الحدث لتحديث أحدث قيمة محفوظة.

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

احتفظ بمفتاح الخانة الحالي عند إعادة تسمية متغير يخزّن الحالة بالفعل.

```rust
let filter = cx.use_state("query", String::new);
```

[التوقيع في Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_state)

#### `use_derived`

احسب قيمة للعرض الحالي، مثل إجمالي سلة التسوّق.

يُستدعى الإغلاق كلما جرى تقييم المكوّن. استخدمه للحسابات الخالصة التي لا تحتاج إلى تخزين النتيجة مؤقتًا.

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn total(cx: &mut Scope<'_>) -> Node {
    let quantity = use_state(|| 3_u32);
    let total_cents = use_derived(|| *quantity.get() * 499);
    let total = format!("${}.{:02}", total_cents / 100, total_cents % 100);
    view! { <Text text={total} /> }
}
```

[التوقيع في Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_derived)

#### `use_memo`

أعد استخدام نتيجة حساب مكلف، مثل قائمة مصفّاة، ما دامت المدخلات ثابتة.

مرّر كل مدخل يتغير ضمن التبعيات. تُقارن التبعيات باستخدام `PartialEq`. عند البحث أدرِج الاستعلام وإصدار السجلات.

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

أعطِ كل حساب مفتاحًا خاصًا به إذا كانت دالة مساعدة تخزّن معاينات عدة سجلات مؤقتًا في نطاق واحد.

```rust
let preview = cx.use_memo(&format!("preview-{id}"), revision, build_preview);
```

[التوقيع في Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_memo)

### الآثار وتصحيح الأخطاء

#### `use_effect`

أنشئ اشتراكًا خارجيًا أو أرسل أمرًا إلى النافذة عند تثبيت المكوّن.

يعمل الإعداد بعد تثبيت الشجرة وعند تغيّر الاعتمادات. مرّر `()` لربطه بمدة تثبيت المكوّن. أرجع دالة تنظيف تلغي الاشتراك قبل إعادة الإعداد وعند إزالة المكوّن. يتخطّى العرض على الخادم الإعداد.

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

عيّن مفتاحًا صريحًا للتأثير داخل دالة مساعدة. استخدم مفاتيح مختلفة عند تكرار استدعائها حتى تكون لكل عملية إعداد دالة تنظيف خاصة بها.

```rust
cx.use_effect("focus-draft", (), move |commands| {
    field.focus(commands);
    None
});
```

[التوقيع في Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_effect)

#### `use_debug_value`

اعرض قيمة مثل حالة الاتصال في أداة فحص المكوّنات.

مرّر دالة إغلاق تنسّق القيمة. يستدعيها إصدار تصحيح الأخطاء.

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn filter(cx: &mut Scope<'_>) -> Node {
    let active = use_state(|| false);
    let toggle = on_press(|event| {
        active.update(event, |previous| !previous);
    });
    let status = if *active.get() { "Open only" } else { "All" };
    use_debug_value(|| status.to_owned());
    view! { <Button action={toggle} label={status} /> }
}
```

أضف تسمية عند الحاجة إلى تمييز عدة قيم تصحيح في أداة الفحص.

```rust
cx.use_debug_value("Task filter", || status.to_owned());
```

[التوقيع في Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_debug_value)

### مراجع القيم والعناصر

#### `use_ref`

احتفظ ببيانات قابلة للتغيير لا تعرضها الواجهة، مثل رمز طلب.

تعيد الخانة نفسها في نسخة المكوّن نفسها القيمة ذاتها من النوع `Rc<RefCell<T>>`. الكتابة عبر المرجع لا تجدول عرضًا جديدًا. أنهِ الاستعارة قبل الحدث التالي.

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn submit(cx: &mut Scope<'_>) -> Node {
    let attempts = use_ref(|| 0_u32);
    let action = on_press(|_| {
        let previous = *attempts.borrow();
        *attempts.borrow_mut() = previous.saturating_add(1);
    });
    view! { <Button action={action} label="Submit" /> }
}
```

أعطِ كل صف مفتاحًا صريحًا عندما تحتفظ دالة مساعدة بمرجع منفصل لكل صف.

```rust
let attempts = cx.use_ref(&format!("attempts-{row_id}"), || 0_u32);
```

[التوقيع في Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_ref)

#### `use_element_ref`

انقل التركيز إلى حقل إدخال أو حدّد جزءًا من نصه من عنصر تحكّم آخر.

اربط المرجع بخاصية JSX ‏`reference`. أرسل الأمر من معالج الحدث أو من أثر بعد تثبيت الشجرة. يجب أن تكون العقدة مثبّتة في النافذة نفسها وأن تدعم الإجراء.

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

استخدم مفتاحًا ثابتًا للعنصر عندما تنشئ حلقة هدف تركيز لكل صف في النطاق نفسه.

```rust
let field = cx.use_element_ref(&format!("order-code-{row_id}"));
```

[التوقيع في Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_element_ref)

#### `use_imperative_ref`

أنشئ مرجعًا محدد النوع في المكوّن الأب للأوامر التي يتيحها الابن.

مرّر المرجع إلى المكوّن الابن. تعيد `current()` القيمة `None` قبل أن يتيح الابن المقبض وبعد إزالته.

```rust
use ffcrate::{
    Node, component,
    hooks::{ElementRef, ImperativeRef, Scope},
    view,
};

struct EditorCommands {
    input: ElementRef,
}

#[component]
fn editor(cx: &mut Scope<'_>, output: &ImperativeRef<EditorCommands>) -> Node {
    let input = use_element_ref();
    use_imperative_handle(output, input, move || EditorCommands { input });
    view! { <Input reference={input} placeholder="Order" /> }
}

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let editor_ref = use_imperative_ref::<EditorCommands>();
    let focus = on_press(|event| {
        if let Some(editor) = editor_ref.current() {
            editor.input.focus(event.commands);
        }
    });
    let field = cx.child("editor", |cx| editor(cx, &editor_ref));
    view! {
        <View class="gap-2">
            {field}
            <Button action={focus} label="Focus editor" />
        </View>
    }
}
```

سمِّ المراجع عندما تنشئ دالة مساعدة للمكوّن الأب مقابض لعدة مكوّنات فرعية في نطاق واحد.

```rust
let editor_ref = cx.use_imperative_ref::<EditorCommands>(&format!("editor-{row_id}"));
```

[التوقيع في Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_imperative_ref)

#### `use_imperative_handle`

أتح من المكوّن الابن عمليات محدّدة، مثل نقل التركيز إلى محرّره.

ينشئ الابن المقبض بعد تثبيت الشجرة. يؤدي تغيّر أحد الاعتمادات إلى استبدال المقبض، وتؤدي إزالة المكوّن إلى مسحه.

```rust
use ffcrate::{
    Node, component,
    hooks::{ElementRef, ImperativeRef, Scope},
    view,
};

struct EditorCommands {
    input: ElementRef,
}

#[component]
fn editor(cx: &mut Scope<'_>, output: &ImperativeRef<EditorCommands>) -> Node {
    let input = use_element_ref();
    use_imperative_handle(output, input, move || EditorCommands { input });
    view! { <Input reference={input} placeholder="Order" /> }
}

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let editor_ref = use_imperative_ref::<EditorCommands>();
    let focus = on_press(|event| {
        if let Some(editor) = editor_ref.current() {
            editor.input.focus(event.commands);
        }
    });
    let field = cx.child("editor", |cx| editor(cx, &editor_ref));
    view! {
        <View class="gap-2">
            {field}
            <Button action={focus} label="Focus editor" />
        </View>
    }
}
```

عيّن مفتاح نشر صريحًا عند إنشاء المقبض في دالة مساعدة من دون `#[component]`.

```rust
cx.use_imperative_handle("editor-commands", output, input, move || EditorCommands { input });
```

[التوقيع في Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_imperative_handle)

### الأحداث

#### `on_press`

عالج تفعيل زر أو عنصر قابل للضغط.

مرّر المعرّف المعاد في خاصية `action` لعنصر التحكم. عند معالجة الحدث يستلم المعالج `HookEvent` يحوي الإجراء والنموذج وأوامر المضيف.

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

احتفظ بمفتاح الإجراء إذا كان استدعاء آخر يستخدمه للوصول إلى هذا المعالج.

```rust
let add = cx.on_press("increment", |event| count.update(event, |n| n.saturating_add(1)));
```

[التوقيع في Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.on_press)

#### `on`

عالج نوعًا محددًا من الأحداث، مثل تغييرات حقل إدخال.

مرّر المعرّف المعاد في خاصية `action` لعنصر التحكم. يعمل المعالج عند تطابق المعرّف و`ActionKind`.

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

استخدم المفتاح الصريح نفسه عندما يرسل عنصر تحكم أنواع أحداث مختلفة إلى معالجات مختلفة.

```rust
let edit = cx.on("search", ActionKind::Change, update_query);
cx.on("search", ActionKind::Submit, submit_query);
```

[التوقيع في Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.on)

### السياق والخدمات والمخازن

#### `use_context`

اقرأ قيمة مشتركة داخل شجرة فرعية، مثل إعدادات الشاشة.

يحدّد `Context<T>` الاسم والنوع والقيمة الافتراضية. يوفّر أقرب مزوّد القيمة للمكوّنات التابعة له.

```rust
use ffcrate::{
    Node, component,
    hooks::{Context, Scope},
    view,
};

static WORKSPACE: Context<&'static str> = Context::new("example.workspace", || "Unassigned");

#[component]
fn badge(cx: &mut Scope<'_>) -> Node {
    let workspace = use_context(&WORKSPACE);
    view! { <Text text={*workspace} /> }
}

#[component]
fn page(cx: &mut Scope<'_>) -> Node {
    let personal = use_state(|| false);
    let switch = on_press(|event| personal.update(event, |value| !value));
    let workspace = if *personal.get() { "Personal" } else { "Team" };
    let badge = cx.provide_context(&WORKSPACE, workspace, |cx| cx.child("badge", badge));
    view! {
        <View class="gap-2">
            {badge}
            <Button action={switch} label="Switch workspace" />
        </View>
    }
}
```

[التوقيع في Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_context)

#### `provide_context`

اضبط قيمة السياق لشاشة أو شجرة فرعية أصغر.

أنشئ العناصر التابعة داخل دالة المزوّد. حافظ على التداخل نفسه أثناء توزيع الأحداث كي يقرأ المعالج السياق نفسه.

```rust
use ffcrate::{
    Node, component,
    hooks::{Context, Scope},
    view,
};

static WORKSPACE: Context<&'static str> = Context::new("example.workspace", || "Unassigned");

#[component]
fn badge(cx: &mut Scope<'_>) -> Node {
    let workspace = use_context(&WORKSPACE);
    view! { <Text text={*workspace} /> }
}

#[component]
fn page(cx: &mut Scope<'_>) -> Node {
    let personal = use_state(|| false);
    let switch = on_press(|event| personal.update(event, |value| !value));
    let workspace = if *personal.get() { "Personal" } else { "Team" };
    let badge = cx.provide_context(&WORKSPACE, workspace, |cx| cx.child("badge", badge));
    view! {
        <View class="gap-2">
            {badge}
            <Button action={switch} label="Switch workspace" />
        </View>
    }
}
```

[التوقيع في Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.provide_context)

#### `use_service`

احصل على الاعتماد بحسب نوعه، مثل مصدر بيانات الشاشة.

يتقدّم أقرب تخصيص على الإعداد على مستوى التطبيق. عالج `MissingService` عند حدود الشاشة ليتمكّن المستخدم من معرفة سبب التعذّر.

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

[التوقيع في Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_service)

#### `provide_services`

وفّر تنفيذًا محليًا، مثل مصدر بيانات بديل لاختبار شاشة.

سجّل التنفيذ البديل عبر `Services::insert` وأنشئ العناصر التابعة داخل نطاق الخدمة. تُستمدّ بقية الخدمات من النطاق الأب.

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

[التوقيع في Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.provide_services)

#### `use_sync_external_store`

زامن المكوّن مع مخزن يمكن أن يتغيّر خارج المشهد.

مرّر معرّف المخزن واشتراكًا قابلًا للإلغاء ودوالّ قراءة لقطتي العميل والخادم. استدعِ `StoreSignal::notify` بعد الكتابة. تُستخدم لقطة الخادم عند العرض الأول خلال ربط الواجهة في المتصفّح.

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

عيّن مفتاح خانة لكل اشتراك تنشئه دالة مساعدة. استخدم معرّفًا مستقلًا للمخزن لاستبدال الاشتراك عندما يتغير مصدره.

```rust
let revision = cx.use_sync_external_store(
    "orders-feed", store_id, subscribe, snapshot, server_snapshot,
);
```

[التوقيع في Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_sync_external_store)

### قياسات النافذة

#### `use_safe_area`

اقرأ هوامش المنطقة الآمنة المتبقية حول المحتوى، مثل المساحة المحجوزة حول نتوء الشاشة. فعّل الميزة `safe-area`.

قد تكون القيمة `None` قبل القياس الأول. طبّق الهوامش المتبقية مرة واحدة. يقيس المضيف التداخل مع لوحة المفاتيح بشكل منفصل.

```rust
#[cfg(feature = "safe-area")]
fn inset_panel(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let insets = cx
        .use_safe_area()
        .unwrap_or(ffcrate::SafeArea::ZERO)
        .insets();
    let padding = ffcrate::Edges {
        top: insets.top() + 12.0,
        bottom: insets.bottom() + 12.0,
        left: insets.left() + 12.0,
        right: insets.right() + 12.0,
    };
    ffcrate::view! {
        <View class="bg-canvas" padding_edges={padding}>
            <Heading level={1} text="Orders" />
        </View>
    }
}
```

[التوقيع في Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_safe_area)

#### `use_dimensions`

اختر تخطيطًا بناءً على مقاس النافذة المقيس، مثل تخطيط مدمج عندما يقلّ العرض عن 700 بكسل.

استخدم `content()` للمساحة المتاحة للمشهد و`window()` للنافذة كاملة. تشمل الميزة `viewport` واجهتَي قياس الأبعاد والاتجاه.

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn window_size(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let width = cx
        .use_dimensions()
        .map_or(0.0, |size| size.content().width());
    let status = if width >= 700.0 { "Wide" } else { "Compact" };
    ffcrate::view! { <Text text={status} /> }
}
```

[التوقيع في Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_dimensions)

#### `use_orientation`

اقرأ اتجاه الواجهة والوضع الفعلي للجهاز.

قد يُبقي قفل التدوير `screen` في الاتجاه العمودي بينما يكون `device` في الوضع الأفقي. عالج القيمة `None` قبل القياس الأول.

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn orientation_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = cx.use_orientation().map_or_else(
        || "Orientation unavailable".into(),
        |value| format!("Screen {:?}", value.screen),
    );
    ffcrate::view! { <Text text={status} /> }
}
```

[التوقيع في Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_orientation)

#### `use_viewport`

اقرأ أبعاد النافذة واتجاهها وهوامشها الآمنة من قياس واحد للمضيف.

استخدم اللقطة عندما يعتمد التخطيط على عدّة قيم أثناء الدوران. يقرأ `snapshot.safe_area()` الهوامش من المراجعة نفسها.

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn geometry_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = match cx.use_viewport() {
        Some(snapshot) => format!(
            "{} px · {:?} · revision {}",
            snapshot.dimensions.content().width(),
            snapshot.orientation.screen,
            snapshot.revision
        ),
        None => "Waiting for window measurement".to_owned(),
    };
    ffcrate::view! { <Text text={status} /> }
}
```

[التوقيع في Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_viewport)

### مهام الخلفية

#### `use_worklet`

اربط المكوّن ببرنامج خلفية ذي اسم، مسجّل لدى المضيف.

يُعيد الخطّاف مقبضًا للبرنامج. في معالج الحدث استدعِ `spawn` لإنشاء عامل و`run` لإرسال مهمة. قبل تشغيل المثال، [Register the background program](/ar/libraries/worklets/).

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

اختر اسمًا واضحًا للخيط للتعرّف عليه في التشخيص، أو للإبقاء على معرّفه مستقلًا عن اسم المتغير المحلي.

```rust
let worker = cx.use_worklet("Order export", PROGRAM);
```

[التوقيع في Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_worklet)

#### `on_worklet`

حدّث الواجهة عندما يبلّغ العامل عن التقدّم أو الاكتمال أو الفشل.

اقرأ الحالة من `event.action.kind` والبيانات من `event.action.value`. عالج الإلغاء والفشل. إذا تزامنت المهام، فأضف معرّف المهمة إلى رسائلها.

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

[التوقيع في Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.on_worklet)

## القيود

- تأثيرات تتطلب مستودع يسبب الانتهاكات.عند إصدار الخادم HTML لا يتم إطلاق الآثار الجانبية.
