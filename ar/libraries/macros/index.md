# وحدات ماكرو الترميز

اكتب شجرة JSX في Rust. تُفحص أصناف التنسيق وتعريفات المسارات عند الترجمة.

المنصات - macOS · Windows :: الشبكة العالمية.

يوسّع `view!` وسوم JSX وخصائصها إلى استدعاءات Rust. ما داخل الأقواس المعقوفة تعبير Rust عادي.

يتحقّق `classes!` من أسماء الأصناف عند الترجمة. يسمّي `#[component]` خانات Hooks من أسماء المتغيرات. يبني `file_routes!` جدول المسارات من الملفات.

## البدء السريع

macOS أو Windows · من جذور المستودع

```sh
cargo run --locked --offline -p ffcrate --example counter
```

ويجمع المثال الجاهز من الأمثلة/counter.rs علامة JSX وتظهر حالة حية.

## JSX

```rust
use ffcrate::{Node, classes, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let ready = use_state(|| false);
    let toggle = on_press(|e| ready.update(e, |value| !value));
    let (rules, text) = if *ready.get() {
        (classes!("bg-accent text-on-accent"), "Report is ready")
    } else {
        (classes!("bg-control text-primary"), "Draft report")
    };

    view! {
        <Pressable key={toggle} action={toggle} class="p-3 rounded-lg">
            <Text text={text} class={rules} padding={12.0} radius={8.0}/>
        </Pressable>
    }
}
```

## Usage

```rust
use ffcrate::{Node, classes, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let ready = use_state(|| false);
    let toggle = on_press(|e| ready.update(e, |value| !value));
    let (rules, text) = if *ready.get() {
        (classes!("bg-accent text-on-accent"), "Report is ready")
    } else {
        (classes!("bg-control text-primary"), "Draft report")
    };

    view! {
        <Pressable key={toggle} action={toggle} class="p-3 rounded-lg ripple">
            <Text text={text} class={rules} padding={8.0} radius={6.0}/>
        </Pressable>
    }
}
```

## Rust API

### علامة وأسلوب

- [`view!`](/api/rust/ffcrate/macro.view.html) :: جمع الحاويات، والضوابط القائمة على البنى، والطبقات من الطراز JSX بطاقات.
- [`classes!`](/api/rust/ffcrate/macro.classes.html) - يفحص المرافق ويعيد مجموعة من القواعد.

### المكونات والطرق

- [`component`](/api/rust/ffcrate_macros/attr.component.html) - Links hooks to slot names and registers the name for DevTools.
- [`file_routes!`](/api/rust/ffcrate/macro.file_routes.html) Creates a route table from files at the assembly stage.

## القيود

- يعود الاعتماد على ماكروات من خلال ffcrate.الخصائص والطبقات يتم التحقق منها عند تجميع المصدر.
