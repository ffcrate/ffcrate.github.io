# الحركات

حرّك تغيّرات الخصائص واستجابة الضغط بإعدادات مشتركة للتوقيت ومنحنى الحركة.

المنصات - macOS · Windows :: الشبكة العالمية.

يحدّد `Transition` الخاصية والمدة ومنحنى الحركة. يحسب العارض الأصلي القيمة عند الرسم، ويستخدم عارض DOM انتقالات CSS.

تراعي الانتقالات تفضيل تقليل الحركة. لتشغيل أصل تصميم، حمّل Lottie أو dotLottie وارسم الإطارات داخل المشهد. [نقل Lottie](/ar/migrate/react-native/lottie/)

## البدء السريع

macOS أو Windows · من جذور المستودع

```sh
cargo run --locked --offline -p ffcrate-gallery
```

في التحكم، اضغط على Advance ثم انقر فوق تأثير الشحن.في Native Storybook يتم تحريك عرض لوحة اليسار أيضًا.

## JSX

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

## Usage

```rust
use ffcrate::{Animate, Easing, Node, Transition, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let width = if *open.get() { 210.0 } else { 42.0 };
    let motion = Transition::new(Animate::Width, 260).easing(Easing::EaseInOut);

    view! {
        <Column align={ffcrate::Align::Start} gap={8.0}>
            <Spacer key={31} width={width} height={22.0} class="bg-accent rounded-lg"
                    transition={motion}/>
            <Button key={toggle} action={toggle} label="Change width"/>
        </Column>
    }
}
```

## Rust API

### الانتقال

- [`Transition::new`](/api/rust/ffcrate/struct.Transition.html#method.new) يحدد الممتلكات والمدة في الألف ثانية.
- [`Animate`](/api/rust/ffcrate/enum.Animate.html) - Available animated properties.
- [`Easing`](/api/rust/ffcrate/enum.Easing.html) - Interpolation curve shape.
- [`Node::transition`](/api/rust/ffcrate/struct.Node.html#method.transition) -أبدلوا الموكب

### رد فعل تفاعلية

- [`Node::ripple`](/api/rust/ffcrate/struct.Node.html#method.ripple) يضيف استجابة بصرية للصحافة.
- [`Progress::loading`](/api/rust/ffcrate/struct.Progress.html#method.loading) - Includes the anticipation effect.
- [`Ui::set_reduced_motion`](/api/rust/ffcrate/struct.Ui.html#method.set_reduced_motion) - Informs the native renderer of the preference for movement.

## القيود

- يتم تطبيق التداخل عندما تتلقى نفس العقد قيمة جديدة من الخصائص.الأصليين Canvas و DOM يأخذون في الاعتبار تفضيل الحركة المقلدة.
