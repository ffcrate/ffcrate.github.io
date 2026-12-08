# React ⁇ FFCrate

انقل شاشة JSX واحدة واختبر حالتها والتنقّل فيها بالسيناريوهات نفسها.

## Migration examples

- [Build a searchable product list](/ar/migrate/react/product-filter/index.md)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `JSX, props, children` | `view!, Node` |
| `className, CSS, flex, grid` | `View, classes!, ColorRole` |
| `useState, setState` | `Scope::use_state, State::update` |
| `useReducer, dispatch` | `Scene::update` |
| `useMemo, selectors` | `use_derived, use_memo` |
| `useEffect, useLayoutEffect` | `Scope::use_effect, WindowCommand` |
| `useRef, forwardRef, useImperativeHandle` | `use_ref, ElementRef, ImperativeRef` |
| `createContext, useSyncExternalStore` | `Context<T>, StoreSignal` |
| `map, key` | `Node::children, Scope::child, GlobalId` |
| `value, onChange, onSubmit` | `Field, ActionKind::Change` |
| `React Router, Outlet, navigate` | `file_routes!, recognize, NavigationStack` |
| `Suspense, lazy, Error Boundary` | `Suspense in view!, Resource, Result` |
| `createPortal, Dialog` | `Portal, Layer, Dialog, GlobalId` |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### خصائص المكوّن وعناصره التابعة

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```tsx
export function OrderRow({ title, urgent }: { title: string; urgent: boolean }) {
  return (
    <div style={{ display: "flex", alignItems: "center", gap: 8 }}>
      <span>{title}</span>
      {urgent && <span>Urgent</span>}
    </div>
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

**التحقّق من التغييرات**

Toggle the flag and keep the enclosing row identity unchanged.

### من CSS إلى العروض والأصناف

اضبط flex أو grid على العرض. انقل التنسيقات الشرطية إلى الخصائص أو أصناف الأدوات. عبّر صراحةً عن سلوك المحدّدات الذي تعتمد عليه الشاشة.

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

**التحقّق من التغييرات**

ضيّق النافذة. تحقّق من التفاف النص ومظهر عناصر التحكّم عند التركيز عليها أو تعطيلها.

[مرجع المثال](/ar/libraries/layout/)

### تحديث الحالة

Start at zero and render the count in the button. Update from the latest count on each press.

```tsx
import { useState } from "react";

export function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(n => n + 1)}>Count {count}</button>;
}
```

`click_count.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn counter(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0u32);
    let add = on_press(|e| count.update(e, |count| count + 1));
    view! { <Button action={add} label={format!("Count {}", count.get())}/> }
}
```

**التحقّق من التغييرات**

Press twice quickly and verify Count 2.

### الإجراءات ودوالّ تحديث الحالة

اربط الأحداث بإجراءات محدّدة النوع. نفّذ انتقال الحالة في `Scene::update` أو استدعِ منه دالة تحديث خالصة.

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**التحقّق من التغييرات**

جرّب Add وReset وإجراءً غير ذي صلة من الحالة الأولية نفسها.

### القيم المشتقة وحفظ نتائج الحساب

احسب القيم المشتقة البسيطة عند بناء العقدة. خزّن الحسابات المكلفة مؤقتًا باستخدام `use_memo` وأدرج كل مدخل قابل للتغيير في الاعتمادات.

`use_memo.rs`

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

**التحقّق من التغييرات**

غيّر السجلات مع إبقاء نصّ البحث نفسه. يجب أن تعرض القائمة المصفّاة السجلات الجديدة.

[مرجع المثال](/ar/libraries/hooks/#api)

### الآثار والتنظيف

نفّذ الطلبات الناتجة عن النقر في معالج الحدث. أنشئ الاشتراكات في `use_effect` وأرجع دالة تنظيف. قِس التخطيط بواجهة المضيف.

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

**التحقّق من التغييرات**

افتح المحرّر وأغلقه وأعد فتحه. يجب أن ينال التركيز بعد تثبيته دون ترك اشتراكات مكرّرة. لا يرسل العرض على الخادم أمر تركيز.

[مرجع المثال](/ar/libraries/hooks/#api)

### المراجع وأوامر المكوّن الابن

استخدم `use_ref` لقيمة قابلة للتعديل و`ElementRef` لحقل مثبّت. أتح عمليات الابن عبر `ImperativeRef`.

`imperative.rs`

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

**التحقّق من التغييرات**

استدعِ أمر التركيز قبل تثبيت المكوّن الابن وبعده. أزل الابن وتحقّق من مسح مقبضه.

[مرجع المثال](/ar/libraries/hooks/#api)

### السياق والمخازن الخارجية

استخدم `Context<T>` لقيمة مشتركة بين العناصر التابعة. للمخزن الخارجي المتغيّر، وفّر اشتراكًا وتنظيفًا ولقطات للعميل والخادم.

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

غيّر المخزن من خارج المكوّن. يجب أن يعرض المكوّن القيمة الجديدة مع الاحتفاظ بحالته المحلية.

[مرجع المثال](/ar/libraries/hooks/#api)

### العناصر الشرطية ومفاتيح القوائم

أنشئ العقد الاختيارية والقوائم في Rust. استخدم معرّف السجل مفتاحًا للصف ونطاق مكوّنه. استخدم `GlobalId` لنقل محتوى مثبّت بين أبوين في النافذة نفسها.

**التحقّق من التغييرات**

أعد ترتيب الصفوف. يجب أن تظلّ المسوّدة والتركيز مرتبطين بالسجلّ نفسه.

### الحقول المضبوطة والتحقّق من الإدخال

احتفظ بالنص المدخَل كمسوّدة. حلّله إلى قيمة منفصلة وتحقّق منها قبل الحفظ. أبقِ التحقّق في معالج الإرسال حتى لو تعطّل الزرّ عند الإدخال غير الصالح.

```tsx
import { useState } from "react";

export function Amount() {
  const [draft, setDraft] = useState("");
  const [saved, setSaved] = useState(0);
  const amount = Number(draft);
  const valid = /^\+?\d+$/.test(draft.trim()) && amount > 0 && amount <= 4_294_967_295;
  return (
    <form onSubmit={event => {
      event.preventDefault();
      if (valid) setSaved(amount);
    }}>
      <label>Quantity <input value={draft} onChange={event => setDraft(event.target.value)} /></label>
      {!valid && <p>Enter a positive integer</p>}
      <button disabled={!valid}>Save</button>
      <p>Saved {saved}</p>
    </form>
  );
}
```

`validation.rs`

```rust
use ffcrate::{ActionKind::*, Node, Semantic, component, hooks::Scope, view};

#[component]
fn amount(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(|| 0u32);
    let value = draft.get().trim().parse::<u32>().ok().filter(|n| *n > 0);
    let edit = on(Change, |e| draft.set(e, e.action.value.clone()));
    let submit = on([Press, Submit], |e| {
        if let Some(value) = value {
            saved.set(e, value);
        }
    });
    let error = if value.is_some() {
        ""
    } else {
        "Enter a positive integer"
    };
    view! {
        <Form action={submit}>
            <Field action={edit} label="Quantity" value={draft.get()} error={error}/>
            <Button action={submit} label="Save" enabled={value.is_some()} semantic={Semantic::Submit}/>
            <Text text={format!("Saved {}", saved.get())}/>
        </Form>
    }
}
```

**التحقّق من التغييرات**

جرّب حقلًا فارغًا وصفرًا وحرفًا و18. يجب ألا يُحفَظ سوى 18.

### عناوين URL والتخطيطات والسجلّ

أبقِ عناوين URL العامة وحلّل معاملاتها عند مطابقة المسار. ابنِ جدول المسارات من الملفات. احفظ مسوّدة كل زيارة في مدخلها في المكدّس وتحقّق من الوصول قبل فتح الشاشة.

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

**التحقّق من التغييرات**

افتح `/orders/1042/` مباشرةً. جرّب `/orders/bad/` وتحقّق من شاشة المعرّف غير الصالح. ارجع وتأكّد من بقاء المسوّدة السابقة.

### التحميل والأخطاء والعرض على الخادم

Put the loading view in the Suspense fallback and read the resource in its child. Render request errors from the result. Handle lazy code loading separately from data loading.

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

**التحقّق من التغييرات**

جرّب استجابة متأخّرة ونجاحًا وخطأً. اقرأ HTML الأولي من الخادم وقارنه بالواجهة بعد ربطها في المتصفّح.

### البوابات ومربّعات الحوار

حدّد الطبقة والموضع الذي يعود إليه التركيز بعد إغلاقها. أبقِ `GlobalId` نفسه إذا انتقل المحرّر بين صف ومربّع حوار في النافذة نفسها.

`layers.rs`

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={9.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Move draft"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

**التحقّق من التغييرات**

اكتب في المحرّر وانقله إلى مربّع الحوار ثم أغلقه. تحقّق من المسوّدة والتركيز.

[مرجع المثال](/ar/libraries/layers/)

252721 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/react/react)

## مقارنة مع FFCrate

### العناصر والمنابر المستهدفة

#### `React`

رد الفعل يصف المكونات في جافاسكريبت والنوع المكبوت، رد الفعل يربط الشجر بالشجرة إلى المصفوف.

[توثيق المشروع](https://react.dev/learn)

#### FFCrate

مشهد ماكروز، يجمّع نود من مكونات Rust، ويمكن فتح مشهد عام في بروزر أو نافذة محلية، لإنقاذ أنواع الدولة وإجراءاتها.

[توثيق FFCrate](/ar/libraries/core/)

### الحالة والتأثيرات

#### `React`

يُعيد ترتيب الوضع المحلي للخطاف، وتُلزم الآثار بالارتباط والإبطال.

[توثيق المشروع](https://react.dev/reference/react/useEffect)

#### FFCrate

المكوّنات تدعم الدولة والتأثيرات، وسيمكّنكم من التعبير صراحة عن نفس السلوك من خلال التحديث والمنظر والنموذج للاختبارات المحددة.

[توثيق FFCrate](/ar/libraries/hooks/)

### HTML and offline

#### `React`

يستطيع React DOM إنشاء HTML الأولي على الخادم وربط React به في المتصفح عبر hydrateRoot.

[توثيق المشروع](https://react.dev/reference/react-dom/server)

#### FFCrate

ينشئ FFCrate ‏HTML من مشهد Rust ويربطه بجلسة Wasm. يستخدم تصدير Storybook عامل Service Worker لإعادة فتح الصفحات العامة دون اتصال.

[توثيق FFCrate](/ar/guides/web/)

## سجّل السلوك الأصلي

خذ واحدة من طراز URL مع التحميل والشكل والنسخ الاحتياطي، اغلق نظام HTML قبل التهوية، وخيارات الاستفسار، وتشكيل قيم على العائدات، وطلبات غير مدفوعة.

## انقل الواجهة

:: تحويل مكونات JSX إلى وظائف تستخدم وجهة النظر؛ التعامل مع الأحداث بشكل منفصل مع Scene::update و Scene::view

## البيانات والمضيف

نقل المواد المعاد صقلها إلى Rust جنبا إلى جنب مع بيانات الاختبارات، أما بالنسبة لتكاملات إدارة الشؤون الإدارية، والبوكات والمخبأ، فتترك حدودا واضحة، ويمكن تحويل مسار واحد إلى مستوى خادم قائم.

## قارن النسختين

Compare direct URL, Back, Tab focus, form error, query cancellation, and hydration to the same input.

[مثال لترحيل شاشة React](/ar/guides/migrate-react/)

[توثيق المشروع](https://react.dev/learn/add-react-to-an-existing-project)

## المكتبات والأدوات

- [shadcn/ui](/ar/migrate/react/shadcn/index.md)
- [Axios](/ar/migrate/react/axios/index.md)
- [بلاي رايت](/ar/migrate/react/playwright/index.md)
- [المادة UI](/ar/migrate/react/mui/index.md)
- [Tailwind CSS](/ar/migrate/react/tailwind/index.md)
- [Storybook](/ar/migrate/react/storybook/index.md)
- [زويست](/ar/migrate/react/zustand/index.md)
- [React Router](/ar/migrate/react/react-router/index.md)
- [TanStack Query](/ar/migrate/react/tanstack-query/index.md)
- [React Hook Form](/ar/migrate/react/react-hook-form/index.md)
- [Zod](/ar/migrate/react/zod/index.md)
- [Motion](/ar/migrate/react/motion/index.md)
- [GSAP](/ar/migrate/react/gsap/index.md)
- [جدول تانستاك](/ar/migrate/react/tanstack-table/index.md)
- [عالم أبولو](/ar/migrate/react/apollo-client/index.md)
- [منح امتيازات راديكس](/ar/migrate/react/radix/index.md)
- [مكتبة اختبار الرد](/ar/migrate/react/react-testing-library/index.md)
- [مجموعة الأدوات الحمراء/منتجات RTK](/ar/migrate/react/redux-toolkit/index.md)
- [TanStack Virtual](/ar/migrate/react/tanstack-virtual/index.md)
