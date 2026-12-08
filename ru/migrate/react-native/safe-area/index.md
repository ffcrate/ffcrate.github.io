# FFCrate - React-Native-Safe-Area-Context

Библиотека · Можно перенести

2 772 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/AppAndFlow/react-native-safe-area-context)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `SafeAreaProvider, useSafeAreaInsets` | `Scope::use_safe_area, SafeArea` |
| `initialWindowMetrics, metrics update` | `use_viewport, ViewportSnapshot` |

## Как перенести

Переведите провайдер и hooks insets в снимок safe-area FFCrate. Вложенным деревьям передавайте уже использованные края и добавляйте отступ один раз.

### Граница safe area

Проверьте, где ОС или родитель уже потребили край. Добавьте только оставшиеся insets и собственный padding.

`use_safe_area.rs`

```rust
#[cfg(feature = "safe-area")]
fn inset_panel(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let insets = cx
        .use_safe_area()
        .unwrap_or(ffcrate::SafeArea::ZERO)
        .insets();
    let padding = ffcrate::Edges {
        top: insets.top() + 12.0,
        bottom: insets.bottom() + 12.0,
        left: insets.left() + 12.0,
        right: insets.right() + 12.0,
    };
    ffcrate::view! {
        <View class="bg-canvas" padding_edges={padding}>
            <Heading level={1} text="Orders" />
        </View>
    }
}
```

**Что проверить**

Проверьте верхнюю область с вырезом и отсутствие двойного отступа.

[Документация к примеру](/ru/libraries/hooks/#api)

### Первый кадр и поворот

До первого измерения используйте выбранный fallback. После поворота принимайте согласованный снимок, если решение зависит и от размеров, и от ориентации.

`use_viewport.rs`

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn geometry_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = match cx.use_viewport() {
        Some(snapshot) => format!(
            "{} px · {:?} · revision {}",
            snapshot.dimensions.content().width(),
            snapshot.orientation.screen,
            snapshot.revision
        ),
        None => "Waiting for window measurement".to_owned(),
    };
    ffcrate::view! { <Text text={status} /> }
}
```

**Что проверить**

Сравните холодный вход, поворот и смену системного размера текста.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте первый кадр, поворот, вырез экрана и клавиатуру. Отдельно сравните snapshot с хостом.

## Что поддерживается в FFCrate

Распределение отступов между системными и собственными панелями определяется приложением.

[Документация FFCrate](/ru/api/#ffcrate-safe-area) · [Первоисточник](https://appandflow.github.io/react-native-safe-area-context/)
