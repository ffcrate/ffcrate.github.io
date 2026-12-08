# Objective-C ⁇ FFCrate

انقل واجهة متحكّم UIKit واحد وأبقِ استدعاءات دورة الحياة مع المضيف الأصلي.

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `UIView, NSView, IBOutlet` | Node, Scene, Action IDs |
| `delegate, target/action, KVO` | `Action, Host adapter, StoreSignal` |
| `NSLayoutConstraint, intrinsicContentSize` | الفيو، وممتلكات الإقامة، والمنظر |
| `UIViewController, NSViewController, NSObject` | مدمجة، أوامر النوافذ، حمولة مطبوعة |
| `NSManagedObjectContext, NSUserDefaults` | ffcrate-db or store, versioned imports |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### هرمية النوافذ والمنظر والضوابط

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```objective-c
#import <UIKit/UIKit.h>

static UIView *OrderRow(NSString *title, BOOL urgent) {
    UILabel *label = [UILabel new];
    label.text = title;
    UIStackView *row = [[UIStackView alloc] initWithArrangedSubviews:@[label]];
    if (urgent) {
        UILabel *badge = [UILabel new];
        badge.text = @"Urgent";
        [row addArrangedSubview:badge];
    }
    return row;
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

### المندوبون، وشركة KVO، وأجهزة النداء المضيفة

إزالة الأهداف/الإجراءات المعروفة لمسرح الأحداث، وأجهزة التحقق الخارجية للتنقيحات والطلقات النظيفة.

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

Remove the container twice and check one update for notification.

[مرجع المثال](/ar/libraries/hooks/#api)

### نقاط العيون والقياس الآلية

إزالة مجموعة القيود على أحجام النوافذ المتعددة إعبر المحور الرئيسي، الحد الأدنى من الحجم، قاعدة التدفق المفرط.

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

تحقق من الموقعين والتوقيع الطويل والمقياس المتغير

[مرجع المثال](/ar/libraries/layout/)

### المندوبون والبيانات الأصلية

وفر حاوية أوبج سي فوق المشهد المترسخ، وتسجيل ملكية المؤشرات وترجمة البيانات على الحدود، والسماح للقيادات بمجموعة معروفة.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**التحقّق من التغييرات**

أرسل نداءً صحيحاً وغير معروف، تحقق من إغلاق المالك.

### NS ManagedObject and File Export

Decode the old type on the ObjC side and prepare a neutral export of values and versions.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**التحقّق من التغييرات**

تحقق من نسخة غير مألوفة، مفتاح مفقود، وإعادة استيراد بعد تحطم.

## مقارنة مع FFCrate

### مشهد داخل التطبيق

#### `Objective-C`

UIKit and AppKit own native windows, submissions and delegates.

[توثيق المشروع](https://developer.apple.com/documentation/uikit)

#### FFCrate

المُحنث يسمح لك بوضع Rust ويستمر المندوب في امتلاك النافذة، وتطبع الأحداث داخل الموقع.

[توثيق FFCrate](/ar/api/#ffcrate-brownfield)

### البيانات والنظم

#### `Objective-C`

الأهداف - جيم تنقل النتائج عن طريق المندوبين وكتل الإنجاز.

[توثيق المشروع](https://developer.apple.com/documentation/foundation/urlsession)

#### FFCrate

ويمكن لمؤسسة FFCrate أن تترك طلبات النظام إلى طبقة السكان الأصليين وأن ترسل قيما جاهزة للنموذج الموحد، وتستخدم نفس مدونة النطاق في مضيفين آخرين.

[توثيق FFCrate](/ar/api/#ffcrate-system)

## سجّل السلوك الأصلي

Find owners of UIViewالمراقب المالي/NSWindow, ARC balance, delegates, selector/KVO chains and background completion blocks.

## انقل الواجهة

اتركوا الملاحه المستضيفه على الطيار وربطوا السطح المتحكم به بعد التحقق من الـ FFI

## البيانات والمضيف

Convert NSString/NSData to UTF-8 and clear-life buffers. Any callbacks from NSURLSession and Core Data backgrounds return queues to the owner.

## قارن النسختين

تحقق من الإخطارات الوطنية بعد إغلاقها، واعتراض مدخلات النظام، وصوت أوفر، وإعادة تأهيل المتحكمين، وعدم تسربات الرشوة.

[توثيق المشروع](https://developer.apple.com/documentation/uikit)

## المكتبات والأدوات

- [إطلاق النار](/ar/migrate/objective-c/alamofire/index.md)
- [AFNetworking](/ar/migrate/objective-c/afnetworking/index.md)
- [SDWebImage](/ar/migrate/objective-c/sdwebimage/index.md)
- [AppKit](/ar/migrate/objective-c/appkit/index.md)
- [AVFoundation](/ar/migrate/objective-c/avfoundation/index.md)
- [البيانات الأساسية](/ar/migrate/objective-c/core-data/index.md)
- [Metal](/ar/migrate/objective-c/metal/index.md)
- [UIKit](/ar/migrate/objective-c/uikit/index.md)
- [URLSession](/ar/migrate/objective-c/urlsession/index.md)
