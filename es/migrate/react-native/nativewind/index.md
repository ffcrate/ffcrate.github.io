# NativeWind → FFCrate

Biblioteca · Cobertura parcial

8,133 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/nativewind/nativewind)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `className, flex, text-xl` | `class, view!` |
| `cssInterop, vars, dark:` | Opciones de componentes, Tema, ColorRole |

## Porta la función

Compare las clases que utiliza con utilidades FFCrate y traduzca las opciones de color como tema. Para reglas de plataforma/media, set View basado en las capacidades de mirador o host.

### Center a styled label

Try the centered layout from the NativeWind installation guide. This set of utilities carries over with the same spelling. Check the [Tailwind class compatibility map](/es/migrate/react-native/tailwind-classes/) before porting other styles. [NativeWind · Installation](https://www.nativewind.dev/docs/getting-started/installation)

```tsx
import { Text, View } from "react-native";

export function StatusScreen() {
  return (
    <View className="flex flex-1 items-center justify-center bg-white">
      <Text className="text-xl font-bold text-blue-500">Ready to ship</Text>
    </View>
  );
}
```

`centered_label.rs`

```rust
use ffcrate::{Node, view};

fn centered_label() -> Node {
    view! {
        <View class="flex flex-1 items-center justify-center bg-white">
            <Text class="text-xl font-bold text-blue-500" text="Ready to ship"/>
        </View>
    }
}
```

**Verifica los cambios**

Resize the parent and check that the label remains centered on both axes. Compare the rendered type and color if the app requires pixel parity.

### Interop, Colores y Modo oscuro

Reemplazar cssInterop con transferencia de parámetro. Paletas dinámicas a través de roles, fichas de clase limitadas se pueden cambiar con un conjunto de opciones.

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

Compruebe el color al cambiar el tema y deshabilitado.

[Referencia del ejemplo](/es/libraries/theme/)

## Comprueba el resultado

Revise el relleno, modo oscuro, hover/focus, y puntos de rotura en su host móvil y navegador.

## Qué admite FFCrate

JS runtime NativeWind y la conversión automática de CSS a props nativos no son compatibles con FFCrate .

[Documentación de FFCrate](/es/guides/styling/) · [Fuente primaria](https://www.nativewind.dev/docs)
