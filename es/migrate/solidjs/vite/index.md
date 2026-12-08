# Vite → FFCrate

Herramienta · Necesita un adaptador

84,356 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/vitejs/vite)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `import.meta.env, dev server, HMR` | Rust / Wasm construir, sitio dev, configuración de host |
| `base, publicDir, dist` | FFCrate Exportaciones y Pistas de Recursos Estaticos |

## Porta la función

Ahorre la base URL, alias, variables y estrategia de activos. Para Rust / Wasm, comience con el script de exportación FFCrate, y deje el Vite existente para la parte JS hasta que sea la salida.

### Construir un cliente, env y proxy

Mover proxies, variables públicas, y el punto de entrada Web por separado. Rust / Wasm y el modo de dev nativo tienen sus propios pasos de actualización.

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

Ejecute una ruta local con un API relativo y procedencia comprobada.

[Referencia del ejemplo](/es/libraries/web/)

### Activos, base y liberación

Revise la raíz del sitio y la política de caché. Ponga los activos públicos en la exportación o pase explícitamente al colector.

`pack.rs`

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let format = use_state(|| 0_usize);
    let change = on_press(|e| format.update(e, |i| (i + 1) % 3));
    let (name, files) = [
        ("Portable", "Application and assets"),
        ("Online", "Installer and mirror URLs"),
        ("Offline", "Installer, index and signed package"),
    ][*format.get()];

    view! {
        <Column gap={8.0}>
            <Text text={name} bold={true}/>
            <Text text={files} wrap={true} color_role={ColorRole::Secondary}/>
            <Button key={change} action={change} label="Next format"/>
        </Column>
    }
}
```

**Verifica los cambios**

Abra una URL profunda, actualice la página y compare la carga de la fuente y la imagen.

[Referencia del ejemplo](/es/libraries/pack/)

## Comprueba el resultado

Comprobar la construcción sin Vite, URLs de recursos, sustitución de origen SSR, y deshabilitar solamente claves de env.

## Qué admite FFCrate

Los plug-ins Vite y JS HMR solo funcionan en su propio árbol.

[Documentación de FFCrate](/es/guides/web/) · [Fuente primaria](https://vite.dev/guide/)
