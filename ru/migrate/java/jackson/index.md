# Джексон FFCrate

Библиотека · Нужен адаптер

2 378 звёзд GitHub · Jackson Core на 2026-12-04. [Источник показателя](https://github.com/FasterXML/jackson-core)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `ObjectMapper, @JsonProperty, @JsonTypeInfo` | Rust struct/enum и кодек |
| `@JsonIgnoreProperties, @JsonCreator, defaults` | проверяемый версионированный импорт |

## Как перенести

Снимите правила сериализации Java-объектов и имя каждого поля протокола. Закрепите внешнее представление DTO контрактными тестами и перенесите только кодеки, необходимые сценарию.

### DTO, поля и полиморфизм

Сохраните wire-имена и значения discriminator при переносе моделей. Сгенерированный enum действий приведите к явным ветвям.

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

Прогоните каждый исторический тип объекта.

### Дефолты и совместимость версий

Определите, что делать с неизвестными, отсутствующими и null полями. Назначьте версию схеме, когда смысл тела меняется.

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

Прочитайте старую фикстуру и неподдерживаемую версию.

## Проверка результата

Сравните такие же JSON для дат, null, неизвестных полей, enum и вложенных коллекций.

## Что поддерживается в FFCrate

Серверный Jackson можно оставить за прежним API. Для Rust явно выберите подход к сериализации и его место в графе сборки.

[Документация FFCrate](/ru/guides/project-structure/) · [Первоисточник](https://github.com/FasterXML/jackson-core)
