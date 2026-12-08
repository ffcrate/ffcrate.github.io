# Vue I18n → FFCrate

Biblioteca · Cobertura parcial

2,723 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/intlify/vue-i18n)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `createI18n, t, plural, fallbackLocale` | Locale, Catálogo y Plural |
| `d(), n(), locale.value, lazy messages` | Locale y una instantánea de la configuración |

## Porta la función

Exportar claves de mensaje, valores comprensibles y reglas plural/select. Adaptar el formato al directorio ffcrate-i18n, guardar los resultados de lenguaje y el formato de fecha.

### Catálogos, retroceso y plural

Coloque las teclas en un directorio verificable. Compare las formas plurales y el retroceso para traducciones perdidas.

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

Compruebe 0, 1, 2 y 5 y la etiqueta local desconocida.

### Formatos y local dinámico

La fecha y el número son formateados por el Locale actual. Para cambiar el idioma, cambie el proveedor y la versión del directorio después de descargar.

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

Cambiar el local con el campo editable abierto y comprobar la entrada.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Verificar bidi, plural en árabe, falta de formato clave y variable en cada local.

## Qué admite FFCrate

El formato de mensaje y la conectividad de lenguaje perezoso deben ser alineados. UCI/plug-ins no se importan automáticamente.

[Documentación de FFCrate](/es/api/#ffcrate-i18n) · [Fuente primaria](https://vue-i18n.intlify.dev/guide/)
