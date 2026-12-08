# svelte-i18n → FFCrate

Biblioteca · Cobertura parcial

1,378 estrellas GitHub al 2026-12-04. [Fuente del indicador](https://github.com/kaisermann/svelte-i18n)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `init, addMessages, $format` | Locale, Catalog y Locale Fallback |
| `locale.set, waitLocale, dictionary` | Subiendo contexto y foto |

## Porta la función

Transfiera sus diccionarios de mensaje, locale store y el desvío al directorio FFCrate, y defina el formato de swap, monedas, fechas y el idioma del primer marco de SSR.

### Registro de diccionarios y formador

Guardar teclas de espacio de nombres y retroceso. Revisar las diferentes formas del número utilizando accesorios antiguos.

`locale.rs`

```rust
#[cfg(feature = "i18n")]
use ffcrate::i18n::Locale;

#[cfg(feature = "i18n")]
fn format_count(preferred: &[&str], fallback: Locale, total: i64) -> String {
    let locale = Locale::choose(preferred.iter().copied(), fallback);
    locale.integer(total)
}
```

**Verifica los cambios**

Abra la página en dos idiomas y compruebe los números.

### Cambiar los mensajes locales y asinc

Actualizar el área una vez que el diccionario esté listo. Para SSR, pasar el primer lugar junto con los datos para evitar cambiar la firma cuando se hidrata.

`context.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Context, Scope},
    view,
};

static WORKSPACE: Context<&'static str> = Context::new("example.workspace", || "Unassigned");

#[component]
fn badge(cx: &mut Scope<'_>) -> Node {
    let workspace = use_context(&WORKSPACE);
    view! { <Text text={*workspace} /> }
}

#[component]
fn page(cx: &mut Scope<'_>) -> Node {
    let personal = use_state(|| false);
    let switch = on_press(|event| personal.update(event, |value| !value));
    let workspace = if *personal.get() { "Personal" } else { "Team" };
    let badge = cx.provide_context(&WORKSPACE, workspace, |cx| cx.child("badge", badge));
    view! {
        <View class="gap-2">
            {badge}
            <Button action={switch} label="Switch workspace" />
        </View>
    }
}
```

**Verifica los cambios**

Abra el primer HTML en el idioma deseado y cambie el local del formulario.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Compruebe el idioma al iniciar sesión directamente en la URL y después de descargar Wasm . Agregue la prueba RTL, clave plural y desconocida.

## Qué admite FFCrate

Para mensajes complejos, primero coincide con la sintaxis original de la UCI con los formatos del directorio local.

[Documentación de FFCrate](/es/api/#ffcrate-i18n) · [Fuente primaria](https://github.com/kaisermann/svelte-i18n)
