# Angular ⁇ FFCrate

انقل مسارًا بنماذجه وحافظ على دورة حياة الخدمات التي يوفّرها حاقن الاعتماديات.

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `@Component, @if, @for, ng-content` | مشاهدة: Rust - نوع، أطفال Node |
| `signal, computed, effect` | `use_state, use_memo, use_effect` |
| `@Injectable, inject, providers` | `Services, use_service, provide_services` |
| `HttpClient, switchMap, AsyncPipe` | ميناء HTTP، طلب الهوية، الصور الخارجية |
| `FormControl, FormGroup, ControlValueAccessor` | فيلد Rust الاستمارة النموذجية، الإجراء كيند: |
| `RouterOutlet, CanActivate, Resolve` | الملف (رويتس) (ليوت ماتش) تحقق من الحدود |
| `Overlay, MatDialog, MAT_DIALOG_DATA` | `Dialog, Portal, Context` |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### العناصر والنماذج والمحتوى المتوقع

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```typescript
import { Component, input } from "@angular/core";

@Component({
  selector: "order-row",
  template: `
    <div style="display: flex; align-items: center; gap: 8px">
      <span>{{ title() }}</span>
      @if (urgent()) { <span>Urgent</span> }
    </div>`,
})
export class OrderRow {
  readonly title = input.required<string>();
  readonly urgent = input.required<boolean>();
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

### الإشارات والحوسبة

ويتتبع النسيج قراءات الإشارة، أما بالنسبة للمخبأ المخصص لمؤسسة FFCrate، فيحدد المعالين صراحة؛ ويتزامن مع المورد في الأثر بعد الالتزام.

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

إستبدلوا مدخل واحد وتحققوا فقط من العد الذي تحتاجونه

[مرجع المثال](/ar/libraries/hooks/#api)

### الخدمات والحقن والمناطق

تطابق الحقن المكسور إلى نوع من Rust أو خيط، اجعلي المقاييس ذات مرة تعيد تحديد الاختبارات في منطقة المشهد.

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

فتح مجالين من مصادر الطلبات المختلفة ومقارنة النتائج.

[مرجع المثال](/ar/libraries/hooks/#api)

### Observable, HTTP and answers

:: الاعتماد على آخر طلب منفصل عن إلغاء النقل - لا يقبل النموذج إلا الهوية المطابقة. ولا تزال الاشتراكات والتصرفات مسؤولية المكيف.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**التحقّق من التغييرات**

The answer to the old query should come last and leave a new result.

### أشكال التفاعل والمصادقة

ابقوا متسخين وملموسين وأخطاء الخواديم في النموذج إذا غيروا سلوك الشكل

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

وينبغي عدم إرسال مدخلات خاطئة من طراز ، وإعادة صياغة مشاريع وأخطاء.

### مخرج، حُراس، حُسم

ربط المخطط العام بفرع طرق الملفات، ووفر حماية البيانات على الخادم، وتحد بشكل منفصل عرض الصفحات العامة والخاصة.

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

Compare direct request without session, return after login and 404.

### تخطي وركّز

يستعاض عن تشكيلة الطبقات بالبيانات وبؤرة تركيز المشهد، وينقل معالَجات معينة عن طريق الدعائم أو السياق.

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

Close Escape and return focus to the opening blue.

[مرجع المثال](/ar/libraries/layers/)

101,717 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/angular/angular)

## مقارنة مع FFCrate

### إدارة الإعالة

#### `Angular`

ويستخدم المشتغلون بالحقن الهرمي ومقدمو الخدمات لأغراض الاعتماد على التطبيقات والأشجار المكوّنة.

[توثيق المشروع](https://angular.dev/guide/di/hierarchical-dependency-injection)

#### FFCrate

فالخدمات تخلق مناطق مصممة بتجاوزات، ويمكن الاستعاضة عن واجهة مستودع واحدة بتنفيذ اختباري واستخدامها في مضيفين مختلفين.

[توثيق FFCrate](/ar/guides/architecture/)

### العلامات والتطورات

#### `Angular`

وتربط النماذج الداخلية المدخلات والنواتج والإشارات بإدارة الشؤون الإدارية.

[توثيق المشروع](https://angular.dev/guide/templates)

#### FFCrate

المنظر، يبني (نود) من ممتلكات قابلة للاختبار، الأحداث تمر بعقد واحد من نوع (سين) يمكن تشغيله في (تيكيت)

[توثيق FFCrate](/ar/libraries/macros/)

## سجّل السلوك الأصلي

Inventory standalone components, dependencies injector, route guards, validators and RxJS operators for a single route.

## انقل الواجهة

نقل النموذج والمستمعين المضيفين إلى المنظر، طباعة الاستمارات، والنباتات العامة أو المهام إلى التوجيهات، استخدام المشهد أو المكونات الخاصة بدورة حياتك.

## البيانات والمضيف

إربطْك Rust الخدمات عن طريق الإنترنت Services::scope أصفي الغاء/الطوابق الرطبة للتدفقات وأطعمي الصور في المشهد خذ حقن الخادم من الخشب

## قارن النسختين

تحقق من النطاقين المحصورين، وتدمير الاشتراكات، والتحقق من صحة الأسينك، وأمن الطرق، والنظام السيماني المتحرك.

[توثيق المشروع](https://angular.dev/guide/di)

## المكتبات والأدوات

- [بلاي رايت](/ar/migrate/angular/playwright/index.md)
- [Tailwind CSS](/ar/migrate/angular/tailwind/index.md)
- [Zod](/ar/migrate/angular/zod/index.md)
- [RxJS](/ar/migrate/angular/rxjs/index.md)
- [المواد الخاملة/مركبة مضغوطة](/ar/migrate/angular/angular-material/index.md)
- [NgRx](/ar/migrate/angular/ngrx/index.md)
- [ngx-translate](/ar/migrate/angular/ngx-translate/index.md)
- [الرادار الأنجليزي](/ar/migrate/angular/angular-router/index.md)
