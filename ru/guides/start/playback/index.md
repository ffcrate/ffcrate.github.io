# Плеер, который продолжает играть при навигации

Управляйте аудиоплеером через хост, показывайте текущее время и сохраняйте экземпляр компонента при смене экранов.

[Быстрый старт обзор](/ru/guides/start/index.md)

## Включите микс и откройте другой экран {#run}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- playback
```

Нажмите `Listen now` на карточке Relay at Dusk. Время и шкала начнут двигаться. Откройте Glass Tide, пока звучит первый микс. Плеер останется под областью прокрутки. Поставьте воспроизведение на паузу, перетащите ползунок и возобновите прослушивание с нового места. В развёрнутом плеере можно переключать треки или перематывать на пять секунд.

## Откройте файл WAV {#open}

Сцена отправляет запрос `Player::open` с путём к файлу WAV из приложения. Нативный хост открывает его через системный медиа-API. В браузерном превью запись играет через Web Audio. Оба хоста возвращают сцене состояние воспроизведения.

```rust src/playback.rs
fn open(
    app: &NightSignal,
    model: &mut Model,
    window: u64,
    track: &Track,
    out: &mut Vec<WindowCommand>,
) {
    let Some(source) = Source::new(app.asset(track, "wav")) else {
        put(model, window, "state", "failed");
        return;
    };
    let ticket = next_ticket(model, window);
    put(model, window, "track", track.id.to_string());
    put(model, window, "scrub", "");
    put(model, window, "position", "0");
    put(
        model,
        window,
        "duration",
        (track.seconds * 1000).to_string(),
    );
    put(model, window, "state", "loading");
    request(
        out,
        PLAYER.open(
            CALLBACK_BASE + ticket * 2,
            &source,
            PlaybackOptions {
                autoplay: true,
                ..PlaybackOptions::default()
            },
        ),
    );
}
```

## Обновляйте время и шкалу {#status}

`PlayerStatus` сообщает текущее время, длительность и состояние плеера. При воспроизведении нативный хост регулярно запрашивает позицию, а браузер читает её по часам аудиоконтекста. Если переключить трек до ответа, сцена отбросит запоздавший ответ по идентификатору команды.

```rust src/playback.rs
fn apply_status(model: &mut Model, window: u64, status: PlayerStatus) {
    let state = match status.playback {
        Playback::Loading => "loading",
        Playback::Ready | Playback::Paused => "paused",
        Playback::Playing => "playing",
        Playback::Ended => "ended",
        Playback::Failed => "failed",
    };
    put(model, window, "state", state);
    put(model, window, "position", status.position_ms.to_string());
    if let Some(duration) = status.duration_ms {
        put(model, window, "duration", duration.to_string());
    }
}
```

## Управление на телефоне и в широком окне {#layout}

На телефоне мини-плеер стоит над вкладками. Коснитесь обложки или потяните её вверх, чтобы развернуть плеер поверх размытого экрана. Потяните обложку или шапку вниз либо нажмите `Minimize player`, чтобы свернуть его. В широком окне у нижнего плеера есть своя шкала, а полный плеер открывается справа. Чтобы закрыть панель, нажмите на затемнение снаружи или на кнопку закрытия.

```rust src/playback.rs
pub(crate) fn deck(app: &NightSignal, model: &Model, view: &View, wide: bool) -> Node {
    let deck = snapshot(model, view.window);
    let summary = view! {
        <Row class="items-center gap-2">
            <Image class="rounded-lg" src={app.asset(deck.track, "jpg")} width={35.0} height={35.0} fit={ImageFit::Cover} />
            <View class="flex-1" gap={2.0}>
                <Text class="text-sm font-bold" text={deck.track.title} color={PAPER} />
                <Text text={&deck.info} color={SUBTLE} font_size={11.0} />
            </View>
        </Row>
    };
    let rail = wide.then(|| view! { <View class="flex-1">{timeline(&deck, 500)}</View> });
    let controls = transport(&deck, 503, false, !wide);
    view! {
        <Row class="items-center" padding_xy={(10.0, 5.0)} gap={7.0}
            background={PANEL} border={BORDER} radius={if wide { 13.0 } else { 21.0 }}>
            {panel::open_control(summary, !wide)}
            {rail}
            <Row class="items-center" gap={5.0}>{controls}</Row>
        </Row>
    }
}
```

## Плеер следует за пальцем {#gesture}

Пока палец движется, сдвигайте плеер по вертикали. После короткого движения верните его на место, а после длинного или резкого движения вниз — сверните. Шкала обрабатывает горизонтальный жест отдельно и отправляет позицию, когда палец поднят. [Доступная шкала перемотки](https://www.w3.org/WAI/ARIA/apg/patterns/slider/examples/slider-seek/)

```rust src/panel.rs
pub(crate) fn compose(
    app: &NightSignal,
    model: &Model,
    window: u64,
    size: Size,
    room: Node,
) -> Node {
    let open = is_open(model, window);
    let drag = drag_offset(model, window);
    let compact = size.width < 630.0;
    let width = if compact {
        size.width
    } else {
        (size.width * 0.55).clamp(345.0, 480.0)
    };
    let height = if compact {
        size.height
    } else {
        (size.height - 20.0).max(0.0)
    };
    let x = if compact {
        0.0
    } else if open {
        size.width - width - 10.0
    } else {
        size.width + 10.0
    };
    let y = if compact {
        ((if open { 0.0 } else { height }) + drag.unwrap_or(0.0)).clamp(0.0, height)
    } else {
        10.0
    };
    let duration = if drag.is_some() { 0 } else { SETTLE_MS };
    let movement = if compact {
        Animate::TranslateY
    } else {
        Animate::TranslateX
    };
    let shade = view! {
        <Pressable key={596} action={CLOSE} accessible_name="Close expanded player"
            width={size.width} height={size.height} background={Color::hex(0x08070c)}
            opacity={if open && !compact { 0.48 } else { 0.0 }} inert={!open || compact}
            transition={Transition::new(Animate::Opacity, SETTLE_MS)} />
    };
    let deck = playback::snapshot(model, window);
    let tint = if compact {
        match deck.track.slug {
            "glass" => Color::rgba(18, 38, 42, 199),
            "blue" => Color::rgba(26, 29, 51, 199),
            _ => Color::rgba(45, 28, 44, 199),
        }
    } else {
        Color::rgba(0, 0, 0, 0)
    };
    let player = view! {
        <View key={597} width={width} height={height} translate={(x, y)} pointer_boundary clip_children
            radius={if compact { (y / 5.0).min(20.0) } else { 20.0 }} inert={!open}
            backdrop_blur={if compact { 20.0 } else { 0.0 }} background={tint}
            transition={Transition::new(movement, duration).easing(Easing::EaseOut)}>
            {expanded(app, &deck, width, height, compact)}
        </View>
    };
    let player = if compact {
        vertical_drag(player)
    } else {
        player
    };
    view! {
        <Stack width={size.width} height={size.height} clip_children>
            {room.inert(open)}
            {shade}
            {player}
        </Stack>
    }
}
```

```rust src/panel.rs
pub(crate) fn update(model: &mut Model, action: &Action) -> bool {
    let window = action.window;
    let open = is_open(model, window);
    match (action.id, action.kind) {
        (OPEN, ActionKind::Press | ActionKind::ItemPress) => settle(model, window, true),
        (CLOSE, ActionKind::Press | ActionKind::ItemPress) => settle(model, window, false),
        (DRAG, ActionKind::PanStart | ActionKind::PanMove) => {
            let offset = if open {
                action.delta.y.max(0.0)
            } else {
                action.delta.y.min(0.0)
            };
            model.set(field(window, "drag"), offset.to_string());
        }
        (DRAG, ActionKind::PanEnd) => {
            let direction = if open { 1.0 } else { -1.0 };
            let distance = action.delta.y * direction;
            let velocity = action
                .gesture
                .map_or(0.0, |event| event.velocity.y.clamp(-1600.0, 1600.0));
            let projected = distance + velocity * direction * 0.12;
            let threshold = if open {
                model.dimensions(window).map_or(108.0, |size| {
                    (size.content().height() * 0.16).clamp(72.0, 128.0)
                })
            } else {
                72.0
            };
            let change = distance >= 12.0 && projected >= threshold;
            settle(model, window, if change { !open } else { open });
        }
        (DRAG, ActionKind::Cancel) => settle(model, window, open),
        _ => return false,
    }
    true
}
```

## Перейдите к выбранному месту записи {#seek}

Выразите положение указателя на шкале как долю её ширины. Умножьте долю на длительность записи, чтобы показать предполагаемую позицию. При отпускании отправьте `Control::SeekMillis` и возьмите фактическую позицию из следующего ответа. Если жест отменён, уберите предварительное значение и снова покажите текущую позицию.

```rust src/playback.rs
fn scrub(model: &mut Model, action: &Action, out: &mut Vec<WindowCommand>) {
    let window = action.window;
    if action.kind == ActionKind::Cancel {
        put(model, window, "scrub", "");
        return;
    }
    let deck = snapshot(model, window);
    let Some(bounds) = action
        .target_bounds
        .filter(|bounds| bounds.width > 0.0 && deck.can_seek)
    else {
        return;
    };
    let fraction = ((action.position.x - bounds.x) / bounds.width).clamp(0.0, 1.0);
    let position = (fraction * deck.duration as f32).round() as u64;
    match action.kind {
        ActionKind::PanStart | ActionKind::PanMove => {
            put(model, window, "scrub", position.to_string())
        }
        ActionKind::Press | ActionKind::PanEnd => seek(model, window, position, out),
        _ => {}
    }
}
```

## Проверьте воспроизведение при навигации {#exercise}

Включите один микс, сохраните другой и откройте `Saved`. Переключите трек, не выходя из подборки. Название должно обновиться, а новая запись — заиграть с начала. [Переходите к тестам интерфейса](/ru/guides/ship/verify/)
