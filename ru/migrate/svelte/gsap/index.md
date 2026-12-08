# GSAP - FFCrate

Библиотека · Частичное покрытие

31 767 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/greensock/GSAP)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `gsap.to/fromTo, timeline, reverse` | Motion, Timing, очередность фаз |
| `context.revert, ScrollTrigger, matchMedia` | скролл, viewport, lifecycle эффекта |

## Как перенести

Сведите timeline к ключевым кадрам, повтору и time offsets. DOM-измерения замените явными координатами. Участки ScrollTrigger сопоставьте событиям viewport и scroll.

### Timeline, fromTo и управление

Разложите timeline в позы и задержки. Укажите, как вычисляется старт при отмене или реверсе.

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

**Что проверить**

Перезапустите переход в середине и убедитесь в непрерывности.

[Документация к примеру](/ru/libraries/animation/)

### ScrollTrigger и очистка

Свяжите прогресс с фактическим offset. Подписки и анимации очищайте при размонтировании и смене условий.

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

**Что проверить**

Прокрутите вниз, измените размер и вернитесь к прежней позиции.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Сравните seek, reverse, completion callbacks и кадры на одной временной шкале с reduced motion.

## Что поддерживается в FFCrate

JS плагины GSAP и DOM scroll triggers требуют отдельного переноса.

[Документация FFCrate](/ru/libraries/animation/) · [Первоисточник](https://gsap.com/docs/v3/)
