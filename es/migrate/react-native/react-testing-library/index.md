# Biblioteca de pruebas de reacción → FFCrate

Biblioteca · Cobertura parcial

19,706 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/testing-library/react-testing-library)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `render, getByRole, userEvent` | FFCrate Harness, Accessible Role, Actions |
| `waitFor, findBy*, act` | Harness::tick , estados explícitos de recursos |

## Porta la función

Reescribir las pruebas alrededor de los nombres disponibles, roles y acciones del usuario. Realizar cheques de escena en Testkit, dejar scripts del navegador en E2E.

### Búsqueda de roles y eventos de usuario

Use the same counter fixture and activate its button by accessible name. The FFCrate control recipe below supplies the button role. Connect the scene to Testkit.

**Исходная интеграция**

```tsx
const user = userEvent.setup();
render(<Counter />);
await user.click(screen.getByRole("button", { name: "Count 0" }));
expect(screen.getByRole("button", { name: "Count 1" })).toBeVisible();
```

**API FFCrate для переноса**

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

Click Count 0 and verify that the accessible button name changes to Count 1.

[Referencia del ejemplo](/es/components/button/)

### Expectativa, limpieza y asincronía

Haga la espera reproducible con el productor de pruebas. Compruebe la expectativa, el resultado y la limpieza sin apegarse a los detalles del árbol interior.

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**Verifica los cambios**

Después de salir, usted no necesita recibir un nuevo texto de la solicitud completada.

## Comprueba el resultado

Compare el enfoque inicial, la presentación de formularios y la declaración de error en los mismos datos de entrada.

## Qué admite FFCrate

Probando las consultas de la Biblioteca DOM siguen siendo aplicables a la página web. Para un anfitrión nativo, utilice su árbol semántico.

[Documentación de FFCrate](/es/api/#ffcrate-testkit) · [Fuente primaria](https://testing-library.com/docs/react-testing-library/intro/)
