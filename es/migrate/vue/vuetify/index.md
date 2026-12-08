# Vuetify → FFCrate

Biblioteca · Cobertura parcial

41,048 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/vuetifyjs/vuetify)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `v-container, v-row, v-col, useDisplay` | Vista, cuadrícula, ColorRole y mirador |
| `v-text-field, v-dialog, v-menu` | `Field, Dialog, Popup/Popover` |

## Porta la función

Recode los roles y tamaños temáticos, v-model al valor y la acción, v-data-table a ffcrate-table . La popover compuesta y el menú reagrupar con Layer y control de enfoque.

### Grid, temas y punto de ruptura

Transfiere los puntos y puntos de ruptura en el espacio de trabajo, lleva las fichas en roles semánticos.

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

Compruebe el cambio de una a dos columnas y cambiar el tema.

[Referencia del ejemplo](/es/libraries/layout/)

### Campos, Dialog y VMenu

La apertura de la capa y el valor de campo se establecen por estado. Guardar etiquetas explícitas, discapacitados y Escape.

`dialog.rs`

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

**Verifica los cambios**

Compare el enfoque y el cierre con un clic en el exterior.

[Referencia del ejemplo](/es/components/dialog/)

## Comprueba el resultado

Compare errores de campo, navegación del teclado, clasificación y densidad receptiva.

## Qué admite FFCrate

El generador de tema y los componentes de material se comportan de manera diferente, y usted necesita imágenes para cada tema.

[Documentación de FFCrate](/es/libraries/controls/) · [Fuente primaria](https://vuetifyjs.com/en/)
