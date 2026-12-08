# ngx-translate → FFCrate

Biblioteca · Cobertura parcial

4,660 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/ngx-translate/core)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `TranslateService, TranslateLoader` | Locale y Catalog |
| `translate pipe, onLangChange, instant` | Contexto:Locale confianza y la imagen observada |

## Porta la función

Mueva las teclas, el desvío de idiomas y las sustituciones al directorio FFCrate. Intercambie el local al estado de la aplicación.

### JSON directorios y retrocesos

Pon las teclas en el catálogo que estás revisando y guarda la regla de la caída. Para los idiomas descargables, cambia la instantánea activa después de obtener el directorio.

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

Compruebe la llave perdida y la etiqueta sin soporte.

### Tubos y cambio de idioma

Reemplazar la tubería con una función de formato fuera de contexto. Cambiar el idioma actualiza la instantánea asociada y las firmas de campo.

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

Cambiar el idioma con el formulario activo y el borrador de comprobación.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Compruebe el cambio de idioma durante el diálogo abierto, clave faltante, y la dirección RTL.

## Qué admite FFCrate

Los descargadores y manipuladores de traducciones perdidas se transfieren como un contrato de adaptador.

[Documentación de FFCrate](/es/api/#ffcrate-i18n) · [Fuente primaria](https://ngx-translate.org/)
