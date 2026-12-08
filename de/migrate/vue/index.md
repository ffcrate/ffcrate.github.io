# Vue → FFCrate

Überführe Template, berechnete Werte und Watcher einer Vue-Komponente in eine Szene mit Abonnements.

## Migration examples

- [Render a filtered list](/de/migrate/vue/filtered-list/index.md)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `SFC, defineProps, v-if, v-for, slot` | Rust Funktion, Ansicht!, Node::children |
| `ref(), reactive(), computed()` | `use_state, use_derived, use_memo` |
| `watch, watchEffect, onMounted` | use_effect, Prozessor der Aktion |
| `v-model, defineEmits` | `Field, Change, State::set` |
| `provide/inject, Pinia` | Context<T>, Services, External Store |
| `Vue Router, RouterView, route.params` | `file_routes!, render_layouts, recognize` |
| `Transition, Teleport, template refs` | `Transition, Portal, ElementRef` |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### Schablonen, Requisiten und Steckplätze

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

**Änderungen überprüfen**

Toggle the flag and keep the enclosing row identity unchanged.

### ref, reaktiv und berechnet

Derivate werden durch die beobachteten Eingaben neu berechnet, um die verglichenen Abhängigkeiten für die Memoisierung zu durchlaufen.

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

**Änderungen überprüfen**

Ändern Sie die Abfrage und die externe Liste separat, um die Relevanz des Ergebnisses zu überprüfen.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Beobachter und Lebenszyklus

Trennen Sie die für die Synchronisation benötigten Beobachtungen von der Änderung des Modells durch das Ereignis, geben Sie die Abhängigkeiten an und bereinigen Sie explizit. Vue flush Timing wird an die entsprechende Commit-Grenze des Hosts übertragen.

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

Schalten Sie die Anmeldung zweimal und stellen Sie sicher, dass das vorherige Abonnement zurückgezogen wird.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Bilaterale Inputs und Emissionen

Legen Sie einen Wert aus einem Zustand fest und schreiben Sie Change in die gleiche Quelle, drücken Sie die öffentliche Veranstaltung Ihres Kindes mit einer Aktions-ID oder einer getippten Handlereingabe aus.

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

**Änderungen überprüfen**

Text eingeben, den Wert aus dem Modell aktualisieren, auf Zurücksetzen und Fehler prüfen.

### Statusbereiche und Umsetzung

Für eine reaktive Ansicht verwenden Sie Context oder ein Snapshot-Abonnement. Implementieren Sie Dienste in einem getippten Bereich und behalten Sie beim Rendern und Senden die gleiche Grenze bei.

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

**Änderungen überprüfen**

Öffnen Sie zwei verschachtelte Bereiche und vergleichen Sie, welche wichtig ist.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### RouterView und Parameter

Name und dynamische Segmente vor der Übertragung entfernen. Schutze und asynchrone Downloads übertragen als Übergänge, jeder mit seinem eigenen überprüfbaren Zustand.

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

**Änderungen überprüfen**

Überprüfen Sie auf direkte Anmeldung, ungültige ID, Zurück und Umleitung.

### Transition, Teleport und DOM Refs

Die Übertragung eines Knotens erfordert eine GlobalId-Übereinstimmung, und der Fokus richtet sich auf ElementRef.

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

**Änderungen überprüfen**

Öffnen Sie das Formular über das Teleport-Äquivalent und überprüfen Sie den Fokus und den Entwurf.

[Referenz zum Beispiel](/de/libraries/layers/)

55.275 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/vuejs/core)

## Vergleich mit FFCrate

### Muster und Status

#### `Vue`

SFC Vue sammelt die Vorlage, das Skript und die Komponentenstile.Reaktive Links sind an Berechnungen und Abonnements beteiligt.

[Projektdokumentation](https://vuejs.org/guide/scaling-up/sfc.html)

#### FFCrate

FFCrate sammelt Markup und Ereignisse in einer Rust-Funktion, die durch Hooks oder eine explizite Szene mit eingegebener Eingabe für Desktop und Web ausgedrückt werden können.

[FFCrate-Dokumentation](/de/libraries/hooks/)

### Thema und Layout

#### `Vue`

Vue verwendet Attribute, Klasse und Scoped CSS innerhalb der SFC.

[Projektdokumentation](https://vuejs.org/guide/essentials/class-and-style.html)

#### FFCrate

Semantische Rollen und überprüfbare FFCrate Rust-Klassen setzen eine gemeinsame Palette und ein gemeinsames Layout. Native und Browser-Hosts lesen die gleichen Projekttoken.

[FFCrate-Dokumentation](/de/guides/styling/)

## Ursprüngliches Verhalten erfassen

Wählen Sie eine Komponente mit v-Modell, Slots, berechnet und watcher. Entfernen Sie die Reihenfolge der Anrufe und überprüfen Sie, wo der Watcher I / O durchführt.

## Ansicht portieren

Slots werden benannte Argumente oder Node, v-model wird Ereignis und Modellwert, berechnet wird Rust-Funktion oder use_memo .

## Daten und Host

Sichern Sie sich den Besitz des Vermögens im Modell, verschieben Sie Abonnements zu use_effect mit Bereinigung. Ersetzen Sie CSS durch das Thema und explizite Stile. Trennen Sie Vue Router und Pinia durch ihre Verträge.

## Beide Versionen vergleichen

Überprüfen Sie das Neumontieren, Zerstören von Abonnements, Bearbeiten über IME, Routenwächter und gehen Sie direkt zur verschachtelten URL.

[Projektdokumentation](https://vuejs.org/guide/introduction.html)

## Bibliotheken und Werkzeuge

- [Axios](/de/migrate/vue/axios/index.md)
- [Vit](/de/migrate/vue/vite/index.md)
- [Nuxt und Nitro](/de/migrate/vue/nuxt/index.md)
- [TanStack Query](/de/migrate/vue/tanstack-query/index.md)
- [Vuetify](/de/migrate/vue/vuetify/index.md)
- [GSAP](/de/migrate/vue/gsap/index.md)
- [Tanstack Tisch](/de/migrate/vue/tanstack-table/index.md)
- [VueUse](/de/migrate/vue/vueuse/index.md)
- [Vitest](/de/migrate/vue/vitest/index.md)
- [Pinia](/de/migrate/vue/pinia/index.md)
- [PrimeVue](/de/migrate/vue/primevue/index.md)
- [VeeValidate](/de/migrate/vue/vee-validate/index.md)
- [TanStack Virtual](/de/migrate/vue/tanstack-virtual/index.md)
- [Vue Router](/de/migrate/vue/vue-router/index.md)
- [V. I18n](/de/migrate/vue/vue-i18n/index.md)
