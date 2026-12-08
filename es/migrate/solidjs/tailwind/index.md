# Tailwind CSS → FFCrate

Herramienta · Recubrimiento parcial

99,118 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/tailwindlabs/tailwindcss)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `flex, grid, gap, p-*` | ¡Vista y clases! |
| `dark:, hover:, sm:, arbitrary values` | papel de los colores, estado de la interfaz de usuario, métricas de la ventana |

## Porta la función

Mueva la paleta y los intervalos a las clases semánticas. Reemplazar los estados flex/grid y hover/focus con los servicios compatibles FFCrate. Opciones de tamaño de pantalla, ponerlo en un diseño.

### Utilidades y diseño

Reescribir las utilidades compatibles con las clases FFCrate compatibles. Los valores específicos de CSS están representados por los campos View.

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

Compruebe la dirección, la brecha, la envoltura y el tamaño de min en un recipiente estrecho.

[Referencia del ejemplo](/es/libraries/layout/)

### Temas y modalidades

Transfiera el significado del tema como un papel. Computación de punto de interrupción de la medición, y selectores desplegables del estado del componente particular.

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**Verifica los cambios**

Cambia el tema y repite la prueba en una pantalla estrecha y ancha.

[Referencia del ejemplo](/es/libraries/theme/)

## Comprueba el resultado

Compare el orden de las sobredefiniciones, las transferencias de filas, tamaños a 320 y 1440 px, RTL y alto contraste.

## Qué admite FFCrate

El marco no desmonta el config de Tailwind y CSS arbitrario sobre lienzo nativo.

[Documentación de FFCrate](/es/guides/styling/) · [Fuente primaria](https://tailwindcss.com/docs/styling-with-utility-classes)
