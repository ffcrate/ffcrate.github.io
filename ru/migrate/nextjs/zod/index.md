# Зод FFCrate

Библиотека · Нужен адаптер

44 601 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/colinhacks/zod)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `z.object, coerce, safeParse` | DTO, FromStr и Result |
| `discriminatedUnion, refine, optional` | Rust enum, Option, проверка домена |

## Как перенести

Сохраните правила parse/safeParse, refinements и преобразования входа. Выразите DTO как Rust-типы, верните путь ошибки к конкретному полю и держите async-проверки отдельно от parse.

### Разбор схем и преобразования

Явно опишите преобразование строки в тип, обязательные поля и ограничения. Соберите ошибки с путём до поля на границе формы.

`validation.rs`

```rust
use ffcrate::{ActionKind::*, Node, Semantic, component, hooks::Scope, view};

#[component]
fn amount(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(|| 0u32);
    let value = draft.get().trim().parse::<u32>().ok().filter(|n| *n > 0);
    let edit = on(Change, |e| draft.set(e, e.action.value.clone()));
    let submit = on([Press, Submit], |e| {
        if let Some(value) = value {
            saved.set(e, value);
        }
    });
    let error = if value.is_some() {
        ""
    } else {
        "Enter a positive integer"
    };
    view! {
        <Form action={submit}>
            <Field action={edit} label="Quantity" value={draft.get()} error={error}/>
            <Button action={submit} label="Save" enabled={value.is_some()} semantic={Semantic::Submit}/>
            <Text text={format!("Saved {}", saved.get())}/>
        </Form>
    }
}
```

**Что проверить**

Проверьте пустой ввод, 0, текст и допустимое значение.

### Варианты, refinements и nullable

Разберите дискриминатор и каждый вариант. Различите отсутствующее и пустое значение до нормализации, если это нужно API.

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

Из старого payload получите то же значение, отклоните неизвестный вариант.

## Проверка результата

Используйте одинаковые валидные и невалидные JSON fixtures, включая unknown fields, union и числовые границы.

## Что поддерживается в FFCrate

FFCrate не включает общий движок схем и генерацию схем из Zod.

[Документация FFCrate](/ru/components/form/) · [Первоисточник](https://zod.dev/)
