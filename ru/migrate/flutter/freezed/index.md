# Замороженный FFCrate

Библиотека · Нужен адаптер

2 198 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/rrousselGit/freezed)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `@freezed, union, copyWith` | `Rust struct, enum, pattern matching` |
| `fromJson, toJson, unionKey` | DTO и версионированный разбор |

## Как перенести

Сопоставьте union variants с Rust enum, value objects — с struct. Определите Clone/PartialEq и схему сериализации отдельно от UI.

### Records, unions и copyWith

Варианты ошибок или действий задайте enum, поля равенства — явными Rust-типами. CopyWith замените нужной структурной записью.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**Что проверить**

Проверьте все ветви старого when/map на fixtures.

### Сериализация и совместимость

Сохраните wire-названия, значения enum и исторические nullable поля. Внесите версию в экспорт при изменении схемы.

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

**Что проверить**

Декодируйте старый payload, незнакомый вариант и отсутствующее значение.

## Проверка результата

Проверьте round-trip существующего JSON, неизвестный tag, nullability и тесты сопоставления вариантов.

## Что поддерживается в FFCrate

Генератор Dart и его JSON convention не запускаются внутри Cargo.

[Документация FFCrate](/ru/guides/project-structure/) · [Первоисточник](https://pub.dev/packages/freezed)
