# Playwright → FFCrate

Herramienta · Necesita un adaptador

101,704 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/microsoft/playwright)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `getByRole, click, expect` | Nodos semánticos, roles y eventos |
| `test fixtures, page.goto, context.setOffline` | publicados web-artifact y Testkit |

## Porta la función

Deje las pruebas del navegador en el borde del artefacto web. Cambie los localizadores en el rol/signatura FFCrate y repita la prueba de hidratación pre/post. Para escenas nativas, utilice el Testkit FFCrate y se ejecuta en dispositivos.

### Localizadores y eventos después de la hidratación

Dejar Playwright en dev. Los roles estables y los nombres disponibles hará que sea más fácil repetir la prueba después de cambiar el árbol.

`button.rs`

```rust
use ffcrate::{Align, ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn button(cx: &mut Scope<'_>) -> Node {
    let saved = use_state(|| false);
    let save = on_press(|e| saved.set(e, true));
    let label = if *saved.get() {
        "preserved"
    } else {
        "Keeping the report"
    };
    view! {
        <Column align={Align::Center}>
            <Button key={save} action={save} label={label}
                    variant={ButtonVariant::Primary} enabled={!*saved.get()}/>
        </Column>
    }
}
```

**Verifica los cambios**

Encontrar el botón por el papel y el nombre y confirmar el cambio de texto.

[Referencia del ejemplo](/es/components/button/)

### SSR, Back and Offline

Guardar E2E para el host del navegador, scripts nativos ejecutar Testkit. Compare HTML antes de descargar Wasm y después del primer evento.

`web.rs`

```rust
use ffcrate::{ActionKind, ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let title = use_state(|| String::from("Design & review"));
    let change = on(ActionKind::Change, |e| {
        title.set(e, e.action.value.clone())
    });

    let page = view! { <Heading level={2} text={title.get().as_str()}/> };
    let html = Dom::new(&page).html();
    view! {
        <Column gap={10.0}>
            <Field key={change} action={change} label="Heading" value={title.get().as_str()}/>
            {page}
            <Text wrap={true} text={html} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

**Verifica los cambios**

Abra la ruta directa y haga clic en Volver a la aplicación offline regular e instalada.

[Referencia del ejemplo](/es/libraries/web/)

## Comprueba el resultado

Ejecutar enlaces directos, Retroceder, SSR, sin conexión, teclado y capturas de pantalla en diferentes motores.

## Qué admite FFCrate

Playwright es apropiado como una herramienta de desarrollo. Los paquetes de aplicaciones no dependen de ella.

[Documentación de FFCrate](/es/guides/web/) · [Fuente primaria](https://playwright.dev/docs/intro)
