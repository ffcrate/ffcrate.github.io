# Vue ⁇ FFCrate

انقل قالب مكوّن Vue وقيمه المحسوبة ومراقبيه إلى مشهد واشتراكاته.

## Migration examples

- [Render a filtered list](/ar/migrate/vue/filtered-list/index.md)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `SFC, defineProps, v-if, v-for, slot` | Rust مهمة، نظرة، Node::children |
| `ref(), reactive(), computed()` | `use_state, use_derived, use_memo` |
| `watch, watchEffect, onMounted` | use_effect, processor of action |
| `v-model, defineEmits` | `Field, Change, State::set` |
| `provide/inject, Pinia` | Context preventing, Services, External Store |
| `Vue Router, RouterView, route.params` | `file_routes!, render_layouts, recognize` |
| `Transition, Teleport, template refs` | `Transition, Portal, ElementRef` |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### النماذج والدعائم والأماكن

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```vue
<script setup lang="ts">
defineProps<{ title: string; urgent: boolean }>();
</script>
<template>
  <div style="display: flex; align-items: center; gap: 8px">
    <span>{{ title }}</span>
    <span v-if="urgent">Urgent</span>
  </div>
</template>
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

### رد الفعل والحساب

فكّر في الأشياء البديلة بقيم صريحة، وتُعاد صياغة المشتقات من خلال المدخلات المُلاحظة، لأغراض التأقلم، وتتجاوز المعالين المُقارنة.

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

تغيير الاستفسار والقائمة الخارجية على حدة للتحقق من أهمية النتيجة.

[مرجع المثال](/ar/libraries/hooks/#api)

### المراقبون ودورة الحياة

فصل الملاحظات اللازمة للتزامن مع تغيير النموذج حسب الحدث، وتحديد المعالين والتنظيف بشكل صريح، ونقل توقيت التنظيف إلى حدود الالتزام المقابلة للمضيف.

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

Switch the sign-in twice and make sure the previous subscription is withdrawn.

[مرجع المثال](/ar/libraries/hooks/#api)

### المدخلات الثنائية والإمبراطوريات

حددي قيمة من الولاية و أكتبي التغيير إلى نفس المصدر و إعبري عن الحدث العام لطفلك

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

Type text, update the value from the model, check for reset and error.

### مجالات الوضع والتنفيذ

وللاطلاع على رأي رد الفعل، استخدام نظام &quot; كونتيكت &quot; أو الاشتراك في التصوير المقطعي، تنفيذ الخدمات عبر منطقة من نوعها، والحفاظ على الحدود نفسها عند إصدارها وإرسالها.

`context.rs`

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

**التحقّق من التغييرات**

فتح مجالين محجوبين ومقارنة أيهما يهم.

[مرجع المثال](/ar/libraries/hooks/#api)

### RouterView and parameters

إزالة الأسماء والقطع الدينامية قبل نقلها - تنقل الحراس والتحميلات المتنازعة كعمليات انتقال، وكل منها له ولاية يمكن التحقق منها.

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

تحقق من الدخول المباشر، هوية غير صحيحة، العودة وإعادة التوجيه.

### منظمة الانتقال، وتليبورت، وإدارة الشؤون الإدارية

(ب) تعيين طبقات المظهر والتحولات التي يمر بها، ويستلزم نقل عقدة واحدة تطابقاً عالمياً، ويوجه التركيز إلى &quot; إيمان ريف &quot; .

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

فتح الاستمارة من خلال معادلة تيليبورت والتحقق من التركيز والمشروع.

[مرجع المثال](/ar/libraries/layers/)

55,275 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/vuejs/core)

## مقارنة مع FFCrate

### أنماط وحالة

#### `Vue`

وتجمع لجنة مصائد الأسماك في جنوب شرق المحيط الأطلسي نماذجها ونماذجها وأساليبها المكوّنة.() وتشترك في عمليات الحساب والاشتراكات روابط تفاعلية.

[توثيق المشروع](https://vuejs.org/guide/scaling-up/sfc.html)

#### FFCrate

FFCrate جمع العلامات والأحداث في Rust الوظيفة، التي يمكن التعبير عنها عن طريق الخطافات أو مشهد واضح يتضمن مدخلات مطبعية للحواسيب المكتبية والشبكة.

[توثيق FFCrate](/ar/libraries/hooks/)

### الموضوع والتصميم

#### `Vue`

Vue uses attributes, class, and scoped CSS within the SFC.

[توثيق المشروع](https://vuejs.org/guide/essentials/class-and-style.html)

#### FFCrate

الأدوار الثابتة والتحقق منها FFCrate Rust الصفوف تُحدّد نباتات ومخططات مشتركة، ويقرأ مُضيفون من السكان الأصليين وذوو الشعر نفس رموز المشروع.

[توثيق FFCrate](/ar/guides/styling/)

## سجّل السلوك الأصلي

اختيار عنصر بجهاز (V-موديل) و(اللوتس) و(بووت) و(بو) و(س) و(س) و(ب) و(ب) و(ب) و(ب) و(ب) و(ب) و(ب) و(ب) و(ب) و(ب) و(ب))

## انقل الواجهة

يستعاض عن علامة SFC بالرأي أو Node. Slots become named arguments or Node, v-model become event and model value, computed becomes Rust function or use_memo.

## البيانات والمضيف

تأمين حيازة الثروة في النموذج، نقل الاشتراكات إلى use_effect (ب) التنظيف - يستعاض عن خدمات الدعم المركزية الواسعة النطاق بالموضوع والأساليب الصريحة - بفصل فوي روتر وبيانيا عن طريق عقودهما.

## قارن النسختين

تحقق من إعادة الصعود، وتدمير الاشتراكات، وتحريرها من خلال IME، وحراس الطرق، والذهاب مباشرة إلى الجبهة الثورية المتحدة المحورة.

[توثيق المشروع](https://vuejs.org/guide/introduction.html)

## المكتبات والأدوات

- [Axios](/ar/migrate/vue/axios/index.md)
- [Vite](/ar/migrate/vue/vite/index.md)
- [Nuxt and Nitro](/ar/migrate/vue/nuxt/index.md)
- [TanStack Query](/ar/migrate/vue/tanstack-query/index.md)
- [خامسا -](/ar/migrate/vue/vuetify/index.md)
- [GSAP](/ar/migrate/vue/gsap/index.md)
- [جدول تانستاك](/ar/migrate/vue/tanstack-table/index.md)
- [VueUse](/ar/migrate/vue/vueuse/index.md)
- [الشاهد](/ar/migrate/vue/vitest/index.md)
- [بانيا](/ar/migrate/vue/pinia/index.md)
- [PrimeVue](/ar/migrate/vue/primevue/index.md)
- [VeeValidate](/ar/migrate/vue/vee-validate/index.md)
- [TanStack Virtual](/ar/migrate/vue/tanstack-virtual/index.md)
- [Vue Router](/ar/migrate/vue/vue-router/index.md)
- [Vue I18n](/ar/migrate/vue/vue-i18n/index.md)
