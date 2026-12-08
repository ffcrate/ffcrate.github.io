# FluentAvalonia FFCrate

Bibliothek · Teilabdeckung

1.630 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/amwx/FluentAvalonia)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `NavigationView, ContentDialog, SettingsExpander` | `NavigationStack, Dialog, Disclosure` |
| `FluentAvaloniaTheme, SymbolIcon` | ColorRole und Typic Icon |

## Funktion portieren

Match NavigationView, Titel, InfoBar und fließende Themen mit View, NavigationStack, Toast und benutzerdefiniertem Hut. Status- und Teamrollen speichern.

### NavigationView, ContentDialog und Einstellungen

Verschieben Sie den Header, den von Ihnen offengelegten Inhalt und seinen Status und speichern Sie die Navigations- und Modalebene unabhängig voneinander.

`disclosure.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn disclosure(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|event| open.update(event, |value| !value));
    let panel = cx.action("panel");
    view! {
        <Disclosure key={toggle} panel={panel} action={toggle} label="More filters" open={*open.get()}>
            <Text text="Review the selected filters." wrap={true} />
        </Disclosure>
    }
}
```

**Änderungen überprüfen**

Öffnen Sie die Einstellungen, ändern Sie den Tab und kommen Sie zurück.

[Referenz zum Beispiel](/de/components/disclosure/)

### Thema und Icons

Überprüfe den allgemeinen Kontrast und die semantischen Transaktionsnamen.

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

Überprüfen Sie das Thema mit einem aktiven Kontextmenü.

[Referenz zum Beispiel](/de/libraries/theme/)

## Ergebnis prüfen

Überprüfen Sie die Offenlegung der Navigation und die Systemskalierung, den Rückgabefokus und das Thema auf zwei Hosts.

## Was FFCrate unterstützt

Verwenden Sie das FFCrate-Thema für eine gemeinsame Benutzeroberfläche und passen Sie Ihre eigenen visuellen Einstellungen für die richtige Plattform an.

[FFCrate-Dokumentation](/de/libraries/controls/) · [Primärquelle](https://github.com/amwx/FluentAvalonia)
