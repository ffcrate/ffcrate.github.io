# JUnit → FFCrate

Biblioteca · Necesita un adaptador

7,065 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/junit-team/junit-framework)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `@Test, @ParameterizedTest, @BeforeEach` | `Cargo test, Rust fixtures` |
| `JUnit extensions, UI assertions` | Testkit para el escenario, carrera separada del anfitrión |

## Porta la función

Mueva las tablas de parámetros y accesorios a Rust, deje las pruebas de contrato de ambas implementaciones en el borde de la antigua API.

### Arreglos, afirmaciones y parametrización

Transferencia de entradas y expectativas, fijar el estado al principio de cada prueba. Los casos Rust recogen una tabla de valores o pruebas individuales.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**Verifica los cambios**

Compare la cobertura de una transición y desviación exitosas.

### Integración y límites del sistema

Ahorre pruebas de servicio Java junto al servidor. Para FFCrate, compruebe la semántica del nodo y el evento, luego confirme el sistema operativo.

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

Haga una carrera con un enfoque real y una sin una ventana de plataforma.

[Referencia del ejemplo](/es/components/button/)

## Comprueba el resultado

Ejecute un antiguo/nuevo conjunto con los mismos datos, compruebe la desintegración y el aislamiento general del estado.

## Qué admite FFCrate

Las extensiones de prueba JVM y el acceso a JDK sólo se utilizan en módulos anteriores.

[Documentación de FFCrate](/es/api/#ffcrate-testkit) · [Fuente primaria](https://docs.junit.org/current/user-guide/)
