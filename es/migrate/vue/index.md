# Vue → FFCrate

Pasa la plantilla, los valores calculados y los observadores de Vue a una escena y sus suscripciones.

## Migration examples

- [Render a filtered list](/es/migrate/vue/filtered-list/index.md)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `SFC, defineProps, v-if, v-for, slot` | Función Rust, vista!, Node::children |
| `ref(), reactive(), computed()` | `use_state, use_derived, use_memo` |
| `watch, watchEffect, onMounted` | use_effect , procesador de acción |
| `v-model, defineEmits` | `Field, Change, State::set` |
| `provide/inject, Pinia` | Contexto referidoT confidencial, Servicios, Tienda externa |
| `Vue Router, RouterView, route.params` | `file_routes!, render_layouts, recognize` |
| `Transition, Teleport, template refs` | `Transition, Portal, ElementRef` |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### Plantillas, propulsores y ranuras

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```vue
<script setup lang="ts">
defineProps<{ title: string; urgent: boolean }>();
</script>
<template>
  <div style="display: flex; align-items: center; gap: 8px">
    <span>{{ title }}</span>
    <span v-if="urgent">Urgent</span>
  </div>
</template>
```

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Verifica los cambios**

Toggle the flag and keep the enclosing row identity unchanged.

### reactivos y calculados

Desmontar los objetos proxy por valores explícitos. Los derivativos son recalculados por los insumos observados, para la memoización, pasan las dependencias comparadas.

`use_memo.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

**Verifica los cambios**

Cambiar la consulta y la lista externa por separado para comprobar la relevancia del resultado.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Observadores y ciclo de vida

Separar las observaciones necesarias para la sincronización del cambio del modelo por el evento. Especifique las dependencias y la limpieza explícitamente. El tiempo de flujo de Vue se transfiere al límite de compromiso correspondiente del host.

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

Cambiar el registro dos veces y asegúrese de que la suscripción anterior se retire.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Entradas bilaterales y emisiones

Establecer un valor de un estado y escribir Cambiar a la misma fuente, expresar el evento público de su hijo con un ID de acción o una entrada de manipulador tipo.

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

Tipo texto, actualizar el valor del modelo, comprobar el reinicio y el error.

### Esferas de situación y aplicación

Para una vista reactiva, utilice Contexto o una suscripción instantánea. Implemente servicios en un área de tipo y mantenga el mismo límite al renderizar y enviar.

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

Abra dos áreas anidadas y compare qué importa.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### RouterView y parámetros

Eliminar nombres y segmentos dinámicos antes de la transferencia. Guardias y descargas asincrónicas se transfiere como transiciones, cada una con su propio estado verificable.

`route_params.rs`

```rust
use ffcrate::{Node, View, file_routes, routing, view};

// index.rs exports PAGE = "orders"; orders/[id].rs exports PAGE = "order".
file_routes!("examples/migration_routes", ROUTES, &'static str);

fn screen(view: &View) -> Node {
    let title = match routing::recognize(ROUTES, &view.route) {
        Some(route) => match route
            .param("id")
            .and_then(|id| id.parse::<u64>().ok())
            .filter(|id| *id > 0)
        {
            Some(id) => format!("Order {id}"),
            None if route.route.page == "orders" => "Orders".to_owned(),
            None => "Order not found".to_owned(),
        },
        None => "Page not found".to_owned(),
    };
    view! { <Heading level={1} text={title} /> }
}
```

**Verifica los cambios**

Check for direct login, invalid ID, Back and redirect.

### Transition, Teleport y DOM refs

Designar las capas y transiciones de la apariencia. La transferencia de un nodo requiere un partido de GlobalId, y el enfoque se dirige a ElementRef.

`layers.rs`

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={9.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Move draft"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

**Verifica los cambios**

Abra el formulario a través del equivalente Teleport y compruebe el enfoque y el borrador.

[Referencia del ejemplo](/es/libraries/layers/)

55,275 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/vuejs/core)

## Comparación con FFCrate

### Patrones y situación

#### `Vue`

SFC Vue recoge los estilos de plantilla, script y componente.Los enlaces activos están involucrados en computación y suscripciones.

[Documentación del proyecto](https://vuejs.org/guide/scaling-up/sfc.html)

#### FFCrate

FFCrate recoge marca y eventos en una función Rust, que puede ser expresada por ganchos o una escena explícita con entrada tipo para escritorio y Web.

[Documentación de FFCrate](/es/libraries/hooks/)

### Tema y diseño

#### `Vue`

Vue utiliza atributos, clase y CSS en el SFC.

[Documentación del proyecto](https://vuejs.org/guide/essentials/class-and-style.html)

#### FFCrate

Los roles semánticos y las clases FFCrate Rust establecen una paleta y diseño común. Los anfitriones nativos y navegadores leen los mismos tokens del proyecto.

[Documentación de FFCrate](/es/guides/styling/)

## Anota el comportamiento original

Seleccione un componente con v-model, ranuras, computación y relojero. Retire el orden de las llamadas y verifique donde el reloj realiza I/O.

## Porta la vista

Reemplazar la marca SFC con vista! o Nodo. Ranuras se llaman argumentos o Nodo, v-model se convierte en evento y valor modelo, computed se convierte en función Rust o use_memo .

## Datos y anfitrión

La posesión segura de la fortuna en el modelo, mover suscripciones a use_effect con limpieza. Reemplazar CSS con el tema y estilos explícitos. Separar Vue Router y Pinia por sus contratos.

## Compara las dos versiones

Revise la re-montaje, destruyendo suscripciones, editando a través de IME, los guardias de ruta, y yendo directamente a la URL anidada.

[Documentación del proyecto](https://vuejs.org/guide/introduction.html)

## Bibliotecas y herramientas

- [Axios](/es/migrate/vue/axios/index.md)
- [Vite](/es/migrate/vue/vite/index.md)
- [Nuxt y Nitro](/es/migrate/vue/nuxt/index.md)
- [TanStack Query](/es/migrate/vue/tanstack-query/index.md)
- [Vuetify](/es/migrate/vue/vuetify/index.md)
- [GSAP](/es/migrate/vue/gsap/index.md)
- [TanStack Table](/es/migrate/vue/tanstack-table/index.md)
- [VueUse](/es/migrate/vue/vueuse/index.md)
- [Vitesta](/es/migrate/vue/vitest/index.md)
- [Pinia](/es/migrate/vue/pinia/index.md)
- [PrimeVue](/es/migrate/vue/primevue/index.md)
- [VeeValidate](/es/migrate/vue/vee-validate/index.md)
- [TanStack Virtual](/es/migrate/vue/tanstack-virtual/index.md)
- [Vue Router](/es/migrate/vue/vue-router/index.md)
- [Vue I18n](/es/migrate/vue/vue-i18n/index.md)
