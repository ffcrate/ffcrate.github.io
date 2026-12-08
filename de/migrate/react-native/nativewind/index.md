# NativeWind → FFCrate

Bibliothek · Teilabdeckung

8.133 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/nativewind/nativewind)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `className, flex, text-xl` | `class, view!` |
| `cssInterop, vars, dark:` | Komponentenoptionen, Thema, ColorRole |

## Funktion portieren

Vergleichen Sie die Klassen, die Sie mit FFCrate-Dienstprogrammen verwenden, und übersetzen Sie die Farboptionen als Thema.

### Center a styled label

Try the centered layout from the NativeWind installation guide. This set of utilities carries over with the same spelling. Check the [Tailwind class compatibility map](/de/migrate/react-native/tailwind-classes/) before porting other styles. [NativeWind · Installation](https://www.nativewind.dev/docs/getting-started/installation)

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

**Änderungen überprüfen**

Resize the parent and check that the label remains centered on both axes. Compare the rendered type and color if the app requires pixel parity.

### Interop, Farben und Dark Mode

Ersetzen Sie cssInterop durch Parametertransfer. Dynamische Paletten durch Rollen, begrenzte Klassen-Token können mit einer Reihe von Optionen ausgetauscht werden.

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

**Änderungen überprüfen**

Überprüfen Sie die Farbe beim Wechsel des Themas und deaktivieren Sie

[Referenz zum Beispiel](/de/libraries/theme/)

## Ergebnis prüfen

Überprüfen Sie Padding, Dark Mode, Hover / Focus und Haltepunkte auf Ihrem mobilen Host und Browser.

## Was FFCrate unterstützt

JS-Laufzeit NativeWind und die automatische Konvertierung von CSS in native Props sind nicht mit FFCrate kompatibel.

[FFCrate-Dokumentation](/de/guides/styling/) · [Primärquelle](https://www.nativewind.dev/docs)
