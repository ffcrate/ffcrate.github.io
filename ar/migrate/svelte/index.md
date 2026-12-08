# Svelte / SvelteKit ⁇ FFCrate

انقل حالة Svelte والقيم المشتقّة، ثم اختبر المسار والنموذج والتحميل في SvelteKit.

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `$state, $derived, $effect` | `use_state, use_derived, use_effect` |
| `{#if}, {#each ... (id)}, {@render}` | مشاهده, Node::children,صانع ينحدر |
| `bind:value, onclick, component prop` | `Field, Change, HookEvent` |
| `writable, derived, setContext` | `StoreSignal, use_context` |
| `+page, +layout, load, form actions` | ملف "روتس" , "إس إس إس إس إس إس إس إس إس إس آر" , خادم "آي أي إس آي" |
| `transition:, animate:flip` | `Motion, Hero, Presence` |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### الحالة الاستباقية والمستمدة

Pass the same box count to both views. The text is derived from that input.

```svelte
<script lang="ts">
  let { boxes }: { boxes: number } = $props();
  let pieces = $derived(boxes * 12);
</script>
<p>{pieces} pieces</p>
```

`pieces.rs`

```rust
fn pieces(boxes: u32) -> ffcrate::Node {
    ffcrate::view! { <Text text={format!("{} pieces", boxes * 12)}/> }
}
```

**التحقّق من التغييرات**

Pass 6 and then 7 boxes. Check for 72 pieces and 84 pieces.

### مصطلحات، مُفتاحة لكل واحد منها، ومُخدّرات

:: وصف فروع مؤسسة Rust العادية وإنقاذ مفتاح كل عنصر، والوسيلة التي ينبغي أن يبنى فيها الطفل في وقت لاحق.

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

Insert and rearrange the row, check its current text and key.

### الملزمة: القيمة والأحداث

يستعاض عن الاتصال ذي الاتجاهين بقيمة النموذج ومعالج التغيير. وينبغي أن تسفر التغييرات الوالدية عن نفس النص الذي ينتج عن مدخلات المستعملين.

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

تحقق من المستجدات الميدانية بعد إعادة البرنامج.

### الأعمال والسياقات

يرجى وصف الشكل ودورة الاشتراك، واستخدام نظام &quot; كونت &quot; في المنطقة المرنة، والمخزن الخارجي للمصدر العام.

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

ويرى مستهلكان تنقيحا واحدا، ويتوقف المستهلك النائي عن تلقي آخر المستجدات.

[مرجع المثال](/ar/libraries/hooks/#api)

### الحزمة والأعمال والطرق

نقل مسارات الملفات ووضعيات شركة HTTP، وتترك إجراءات الاستمارة مجهز الخادم، وتزود العميل بعقد نتيجة وخطأ.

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

تحقق من الدخول المباشر والخلف والتكرار بعد 422.

### الانتقال والتقديرات المحلية

حلّ انتقال المظهر، والتنقل بين التظاهرات، وإعادة ترتيب القائمة، وحافظ على طريقة تقليل الحركة ومدة الإدارة.

`animation.rs`

```rust
use ffcrate::{Animate, ColorRole, Easing, Node, Transition, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let width = if *open.get() { 210.0 } else { 42.0 };
    let motion = Transition::new(Animate::Width, 260).easing(Easing::EaseInOut);

    view! {
        <Column align={ffcrate::Align::Start} gap={12.0}>
            <Spacer key={31} width={width} height={40.0} radius={8.0}
                    background_role={ColorRole::Accent} transition={motion}/>
            <Button key={toggle} action={toggle} label="Expand / collapse"/>
        </Column>
    }
}
```

**التحقّق من التغييرات**

Compare the rapid unfolding, reverse and order of the elements.

[مرجع المثال](/ar/libraries/animation/)

90,200 GitHub · Svelte stars at 2026-12-04. [مصدر المؤشر](https://github.com/sveltejs/svelte)

## مقارنة مع FFCrate

### رد الفعل المحلي

#### `Svelte / SvelteKit`

وتُستخدم المُخَفَّلات في أغراض الدولة، والحساب، والآثار المكوِّنة.

[توثيق المشروع](https://svelte.dev/docs/svelte/what-are-runes)

#### FFCrate

FFCrate عروض Rustنفس الأحداث يمكن أن تُؤدى في (تيكيت) وفي نافذة النظام

[توثيق FFCrate](/ar/libraries/hooks/)

### ناتج الموظفين

#### `Svelte / SvelteKit`

SvelteKit links layout, page data, and routes for SSR.

[توثيق المشروع](https://svelte.dev/docs/kit/introduction)

#### FFCrate

FFCrate استخدامات مشتركة Rust مشهد HTML, DOM/Wasm والتطبيقات المحلية - تشمل الصادرات الثابتة على شبكة الإنترنت الإطلاق خارج الشبكة.

[توثيق FFCrate](/ar/guides/web/)

## سجّل السلوك الأصلي

تحديد الدعائم والقنابل والملزمات، والأثر المستمد من الدولة/الدولار/الدولار، والشحن، والصفحات، وقياس الشكل عند تقديمه مع الورقة المشتركة ودونها.

## انقل الواجهة

مقارنة بالدولة إلى النموذج أو use_state، المشتقة إلى use_memo، التأثير على use_effect بعد ارتكابها، والمحاليح هي مدخلات Node، والانتقالات هي الحركة.

## البيانات والمضيف

إتركْ +page.server and form actions on the old server. Transfer typed data to SSR and router. Restore native form semantics and redirect policy.

## قارن النسختين

تحقق من نماذج التقديم المزدوجة، والتخطيط للخطأ، والتركيز/الإغلاق، ومعدلات HTML قبل التهوية.

[توثيق المشروع](https://svelte.dev/docs/kit/introduction)

## المكتبات والأدوات

- [بلاي رايت](/ar/migrate/svelte/playwright/index.md)
- [Tailwind CSS](/ar/migrate/svelte/tailwind/index.md)
- [Vite](/ar/migrate/svelte/vite/index.md)
- [GSAP](/ar/migrate/svelte/gsap/index.md)
- [SvelteKit](/ar/migrate/svelte/sveltekit/index.md)
- [الشاهد](/ar/migrate/svelte/vitest/index.md)
- [svelte-i18n](/ar/migrate/svelte/svelte-i18n/index.md)
