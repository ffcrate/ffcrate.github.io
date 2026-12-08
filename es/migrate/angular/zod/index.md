# Zod → FFCrate

Biblioteca · Necesita un adaptador

44,601 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/colinhacks/zod)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `z.object, coerce, safeParse` | DTO, FromStr and Result |
| `discriminatedUnion, refine, optional` | Rust enum, Opción, Verificación de dominio |

## Porta la función

Guardar las reglas de parse/safeParse, refinamientos y conversiones de inicio de sesión. Express DTOs como tipos Rust, devolver el camino de error a un campo específico, y mantener cheques de async separados de parse.

### Análisis y transformación esquemas

Describir explícitamente la conversión de línea a tipo, campos obligatorios y limitaciones. Recoger errores con el camino al campo en el límite de formularios.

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

**Verifica los cambios**

Compruebe la entrada vacía, 0, texto y el valor permitido.

### Opciones, refinamientos y nulables

Desmontar el discriminador y cada opción. Destinguir entre el valor perdido y el valor vacío antes de la normalización, si el API lo necesita.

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

**Verifica los cambios**

De la vieja carga de pago obtienes el mismo valor, rechaza la opción desconocida.

## Comprueba el resultado

Utilice las mismas características válidas e inválidas de JSON, incluyendo campos desconocidos, unión y límites numéricos.

## Qué admite FFCrate

FFCrate no incluye un motor de circuito común o generación de esquemas de Zod.

[Documentación de FFCrate](/es/components/form/) · [Fuente primaria](https://zod.dev/)
