# Multiplataforma de composición → FFCrate

UI-tulkit · Recubrimiento parcial

19,513 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/JetBrains/compose-multiplatform)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `@Composable, Row, Column, MaterialTheme` | `View, Node, ColorRole` |
| `remember, derivedStateOf, DisposableEffect` | `use_state, use_derived, use_effect` |

## Porta la función

Mover composables, Modificador, Recuerde y ComposiciónLocal al esquema, por separado ejecutar disponibilidad. Las liberaciones comunes complejas se descomponen por los anfitriones objetivo.

### Composable, Modificador y tema

Mueva la configuración de diseño y el orden de los modificadores de medición. Utilice los colores semánticos como fichas de aplicación en todos los hosts.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**Verifica los cambios**

Compare tamaños y fuente en Android y escritorio.

[Referencia del ejemplo](/es/libraries/layout/)

### Efectos estatales y secundarios

Hacer explícitas las claves de estado. En efecto, liberar recursos cuando cambie las dependencias.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**Verifica los cambios**

Remodel la tarjeta, luego eliminarla y comprobar la limpieza.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Limitaciones de contraste, dirección de diseño, animación y modelo de ciclo de vida de Android, iOS, y la Web.

## Qué admite FFCrate

Tiempo de ejecución, Skiko y Kotlin Native no se integran automáticamente en la madera Rust.

[Documentación de FFCrate](/es/libraries/layout/) · [Fuente primaria](https://www.jetbrains.com/compose-multiplatform/)
