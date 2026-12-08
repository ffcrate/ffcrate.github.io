# Zod → FFCrate

Library · Needs an adapter

44,601 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/colinhacks/zod)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `z.object, coerce, safeParse` | DTO, FromStr and Result |
| `discriminatedUnion, refine, optional` | Rust enum, Option, Domain Verification |

## Port the feature

Save the parse/safeParse rules, refinements, and login conversions. Express DTOs as Rust types, return the error path to a specific field, and keep async checks separate from parse.

### Schematic analysis and transformation

Explicitly describe the line-to-type conversion, mandatory fields, and constraints. Collect errors with the path to the field at the form boundary.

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

**Check your changes**

Check the empty input, 0, text and allowable value.

### Options, refinements and nullables

Disassemble the discriminator and each option. Distinguish between the missing and the empty value before normalization, if the API needs it.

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

**Check your changes**

From the old payload you get the same value, reject the unknown option.

## Verify the result

Use the same valid and invalid JSON fixtures, including unknown fields, union, and numerical boundaries.

## What FFCrate supports

FFCrate does not include a common circuit engine or schema generation from Zod.

[FFCrate documentation](/components/form/) · [Primary source](https://zod.dev/)
