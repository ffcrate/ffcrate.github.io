# Лотти - FFCrate

Библиотека · Частичное покрытие

32 786 звёзд GitHub · lottie-web на 2026-12-04. [Источник показателя](https://github.com/airbnb/lottie-web)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Lottie JSON, TGS, dotLottie` | `Lottie::parse, DotLottie::animation, Node::lottie_frame` |
| `markers, playSegments, dotLottie themes` | `Playback, Lottie::markers, DotLottie::animation_with_theme` |

## Как перенести

Откройте JSON Lottie или TGS через `Lottie::parse`. В архиве dotLottie выберите композицию через `DotLottie::animation`. Включите Cargo feature `lottie`, чтобы отрисовать выбранный кадр в сцене.

### Загрузите композицию и отрисуйте кадр

Разберите файл один раз и храните композицию в приложении. Если JSON ссылается на внешние ресурсы, предоставьте их загрузчику через `Lottie::parse_with_assets`. Передайте представлению текущий кадр.

`lottie_frame.rs`

```rust
use ffcrate::{
    Node,
    media::animation::{DotLottie, Error, Lottie, Palette},
    view,
};

fn open_animation(bundle: &[u8], animation: &str) -> Result<Lottie, Error> {
    DotLottie::parse(bundle)?.animation(animation)
}

fn animation_view(clip: &Lottie, frame: f64) -> Result<Node, Error> {
    let art = Node::lottie_frame(clip, frame, [144, 144], Palette::default())?
        .accessible_name("Orbit animation");
    Ok(view! { <View>{art}</View> })
}
```

**Что проверить**

Откройте композицию из пакета и сравните первый, средний и последний кадры с исходным плеером.

### Сохраните позицию и обработайте неподдерживаемые эффекты

Храните отрезок и прошедшее время в `Playback`. В dotLottie 2 выбирайте тему по имени через `animation_with_theme`. При смене темы оставляйте текущий кадр. Если `unsupported()` сообщает о нужном эффекте, используйте для этой композиции заранее отрисованный ресурс.

**Что проверить**

Поставьте на паузу у маркера, смените тему и продолжите. Убедитесь, что кадр остался в том же отрезке.

## Проверка результата

В примере Animation запустите Orbit, поставьте на паузу и нажмите Step. Смените палитру и проверьте, что номер кадра не изменился. Сравните свою композицию в обоих плеерах на одних и тех же кадрах.

## Что поддерживается в FFCrate

Рендерер поддерживает 2D-фигуры, градиенты, маски, подложки matte, изображения PNG и экспортированные глифы текста. Для сложных эффектов After Effects, выражений и конечных автоматов dotLottie нужен другой способ воспроизведения. Перед выпуском проверьте Lottie::unsupported и сравните отрисованные кадры.

[Документация FFCrate](/ru/libraries/animation/) · [Первоисточник](https://lottie.github.io/lottie-spec/1.0.1/)
