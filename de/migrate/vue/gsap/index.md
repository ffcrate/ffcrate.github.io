# GSAP → FFCrate

Bibliothek · Teilabdeckung

31.767 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/greensock/GSAP)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `gsap.to/fromTo, timeline, reverse` | Bewegung, Timing, Phasenfolge |
| `context.revert, ScrollTrigger, matchMedia` | Scroll, Viewport, Lebenszykluseffekt |

## Funktion portieren

Zeitachse auf Schlüsselrahmen reduzieren, Wiederholungs- und Zeitversätze wiederholen, DOM-Messungen durch explizite Koordinaten ersetzen, ScrollTrigger-Plots Viewport- und Scroll-Ereignisse abgleichen.

### Timeline, FromTo und Management

Zerlegen Sie die Zeitleiste in Haltungen und Verzögerungen. Geben Sie an, wie der Start berechnet wird, wenn Sie abbrechen oder umkehren.

`animation.rs`

```rust
use ffcrate::{Animate, ColorRole, Easing, Node, Transition, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let width = if *open.get() { 210.0 } else { 42.0 };
    let motion = Transition::new(Animate::Width, 260).easing(Easing::EaseInOut);

    view! {
        <Column align={ffcrate::Align::Start} gap={12.0}>
            <Spacer key={31} width={width} height={40.0} radius={8.0}
                    background_role={ColorRole::Accent} transition={motion}/>
            <Button key={toggle} action={toggle} label="Expand / collapse"/>
        </Column>
    }
}
```

**Änderungen überprüfen**

Starten Sie den Übergang in der Mitte und stellen Sie sicher, dass er kontinuierlich ist.

[Referenz zum Beispiel](/de/libraries/animation/)

### ScrollTrigger und Cleanup

Fortschritt mit dem tatsächlichen Offset verknüpfen: Abonnements und Animationen beim Abheben und Ändern der Bedingungen.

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

**Änderungen überprüfen**

Scrollen Sie nach unten, ändern Sie die Größe und kehren Sie zu Ihrer vorherigen Position zurück.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Vergleichen Sie Such-, Rückwärts-, Abschluss-Callbacks und Frames auf derselben Zeitachse mit reduzierter Bewegung.

## Was FFCrate unterstützt

Die JS-Plugins GSAP und DOM Scroll Trigger erfordern eine separate Übertragung.

[FFCrate-Dokumentation](/de/libraries/animation/) · [Primärquelle](https://gsap.com/docs/v3/)
