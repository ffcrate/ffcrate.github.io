# Flutter ⁇ FFCrate

انقل مسارًا من Widgets وقارن التخطيط والتركيز وحالة المسار بتطبيق Flutter الأصلي.

## Migration examples

- [Generate the next word pair](/ar/migrate/flutter/word-pair/index.md)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `StatelessWidget, Widget build, child` | `view!, Node` |
| `BoxConstraints, Flexible, Expanded, GridView` | `View, Basis, flex, grid` |
| `StatefulWidget, setState, initState, dispose` | `Scope, use_state, use_effect` |
| `TextEditingController, FocusNode, Form` | `Field, ElementRef` |
| `ListView.builder, SliverList, ScrollController` | `ScrollView, FlashList, VirtualRows` |
| `Navigator.push, PopScope, go_router` | `NavigationStack, file_routes!, DeepLinks` |
| `FutureBuilder, StreamBuilder` | `Resource, Suspense, StoreSignal` |
| `MethodChannel, Semantics, plugin` | `Request, Reply, AccessibleRole` |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### مدخلات الودجات وعناصرها التابعة

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```dart
import 'package:flutter/widgets.dart';

class OrderRow extends StatelessWidget {
  const OrderRow({super.key, required this.title, required this.urgent});
  final String title;
  final bool urgent;

  @override
  Widget build(BuildContext context) => Row(
    children: [Text(title), if (urgent) const Text('Urgent')],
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

### القيود وflex وgrid

قِس التخطيطات التي تعتمد عليها في Flutter. اضبط الحدود والتمدد والانكماش والالتفاف على `View`، ثم قارِن توزيع العناصر التابعة.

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

قارن عنوانًا طويلًا في صفّ بعرض 320 و1024 بكسل منطقيًا.

[مرجع المثال](/ar/libraries/layout/)

### حالة المكوّن والتنظيف

احفظ الحالة في خانة مسمّاة باستخدام `use_state`. أنشئ الاشتراك في `use_effect` وأعد دالة تنظيف للموارد التي يحرّرها Flutter في `dispose`.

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

افتح نسختين. غيّر قيمة في إحداهما ثم أغلقهما. تحقّق من استقلال حالتيهما وإلغاء الاشتراكين.

[مرجع المثال](/ar/libraries/hooks/#api)

### تحرير النصّ والتركيز

افصل مسوّدة النصّ عن القيمة المحفوظة في النموذج. أرسل أوامر التركيز والتحديد إلى الحقل عبر `ElementRef`.

`use_element_ref.rs`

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

**التحقّق من التغييرات**

انقل التركيز بزرّ، وحدّد النصّ، ثم جرّب أوامر التحرير التي يدعمها المضيف.

[مرجع المثال](/ar/libraries/hooks/#api)

### التمرير والقوائم الطويلة

اختر حاوية تمرير وطريقة لحساب ارتفاع الصف. أبقِ السجلّ المرئي عند إضافة البيانات. انقل كلّ سلوك خاص بـsliver تعتمد عليه الشاشة على حدة.

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**التحقّق من التغييرات**

حمّل صفحة أخرى وغادر القائمة ثم عُد إليها. تأكّد من استعادة السجل الصحيح وموضع التمرير.

[مرجع المثال](/ar/components/virtual-rows/)

### التنقّل واستعادة الحالة

امنح كلّ مدخل في المكدّس حالته الخاصة. عالج الرجوع في النظام والمسوّدات غير المحفوظة ونتائج الشاشات المغلقة في نموذج التنقّل.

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

افتح العنصر نفسه مرّتين وعدّل المسوّدتين. أغلق الشاشة العليا وتأكّد من احتفاظ الشاشة الأولى بمسوّدتها.

[مرجع المثال](/ar/libraries/routing/)

### النتائج غير المتزامنة والتدفّقات

مثّل انتظار الطلب ونجاحه وفشله بوضوح. لتيّار من التغييرات، وفّر لقطة حالية واشتراكًا يمكن للمكوّن إلغاؤه.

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

اعرض التحميل والنجاح والخطأ. انتقل إلى شاشة أخرى قبل الردّ وتأكّد من أنّه لا يحدّثها.

### الملحقات وتسهيل الاستخدام

احصر طلبات كلّ ملحق وردوده وأذوناته. عيّن أسماءً وأدوارًا وإجراءات لتسهيل الاستخدام على عقد المشهد واختبر جسر المضيف على الجهاز المستهدف.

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

**التحقّق من التغييرات**

ارفض إذنًا وافحص الواجهة الناتجة. استخدم قارئ الشاشة للعثور على عنصر التحكّم المعني وتفعيله.

"582 181" نجوم "جيت هوب" في 2026-12-04 [مصدر المؤشر](https://github.com/flutter/flutter)

## مقارنة مع FFCrate

### السيناريوهات والنواتج

#### `Flutter`

يبني Flutter الشاشات من Widgets في Dart. تتحكّم أشجار العناصر وكائنات الرسم في التخطيط والرسم لدى Flutter.

[توثيق المشروع](https://docs.flutter.dev/resources/architectural-overview)

#### FFCrate

يبني FFCrate شجرة عقد في Rust. ترسمها المضيفات الأصلية عبر Canvas، ويولّد مضيف الويب HTML دلاليًا ويحدّث DOM من Wasm.

[توثيق FFCrate](/ar/libraries/web/)

### العمل مع المنبر

#### `Flutter`

"اللوجان الفالتر" يرسل نداءات للمضيف عبر قنوات المنصات أو "ف.إ.ف.ت"

[توثيق المشروع](https://docs.flutter.dev/platform-integration/platform-channels)

#### FFCrate

FFCrate delivers platform Rust -APIs for files, windows, media and system events in the first-party Cargo graph.

[توثيق FFCrate](/ar/api/)

### استعادة العينات

#### `Flutter`

(فلاتر) يستخدم المفاتيح وآليات الاستعادة لتخزين ولاية (يو آي)

[توثيق المشروع](https://docs.flutter.dev/platform-integration/android/restore-state-android)

#### FFCrate

In NavigationStack FFCrate, each record has its own key, draft, input history, and scroll position.

[توثيق FFCrate](/ar/components/navigation-stack/)

## سجّل السلوك الأصلي

(لوك فيدغيت كي) (لوك ويدغيت) و (نافيجاتور) و (نافيجاتور) و (برانش)

## انقل الواجهة

نشر التعاويذ إلى النود والفيو والصحافة، وترك دولة في سيني/كونبونت سيني، وقيود القياس، والدقيق، والمنطقة الآمنة، والسيمان، والتركيز على كل مضيف.

## البيانات والمضيف

Extract rules from Dart and transfer inputs and results to Rust.Agree on the data owner and platform adapter boundaries before removing MethodChannel.

## قارن النسختين

مقارنة بالإطار الأول، والتكسير والنص مع الحجم الموسّع للعنوان، والعودة إلى الشاشة، وإعادة المشروع بعد العودة.

[توثيق المشروع](https://docs.flutter.dev/resources/architectural-overview)

## المكتبات والأدوات

- [Lottie](/ar/migrate/flutter/lottie/index.md)
- [Dio](/ar/migrate/flutter/dio/index.md)
- [Bloc / flutter_bloc](/ar/migrate/flutter/flutter-bloc/index.md)
- [FlutterFire/ Firebase](/ar/migrate/flutter/flutter-firebase/index.md)
- [Riverpod](/ar/migrate/flutter/riverpod/index.md)
- [مُقدِّم/غير مُذكِّر](/ar/migrate/flutter/flutter-provider/index.md)
- [flutter_hooks](/ar/migrate/flutter/flutter-hooks/index.md)
- [Drift](/ar/migrate/flutter/drift/index.md)
- [Freezed](/ar/migrate/flutter/freezed/index.md)
- [permission_handler](/ar/migrate/flutter/flutter-permission-handler/index.md)
- [Rive](/ar/migrate/flutter/rive/index.md)
- [آخر/إدماج - آخر](/ar/migrate/flutter/flutter-test/index.md)
- [go_router](/ar/migrate/flutter/go-router/index.md)
- [shared_preferences](/ar/migrate/flutter/shared-preferences/index.md)
- [video_player](/ar/migrate/flutter/flutter-video/index.md)
