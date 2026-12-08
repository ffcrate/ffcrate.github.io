# Abre una mezcla y vuelve a la búsqueda

Usa una pila de navegación para el estado de cada pantalla y el identificador de la mezcla para guardar las favoritas.

[Resumen de inicio rápido](/es/guides/start/index.md)

## Abre los detalles y vuelve {#run}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- navigation
```

Busca `glass`, abre Glass Tide y pulsa `Save`. Pulsa `Back` y comprueba que la consulta sigue en el campo. Abre `Saved` desde las pestañas inferiores en el teléfono o desde la cabecera en una ventana ancha. Glass Tide debe aparecer en la lista.

## Construye la ruta a partir de los datos de la pista {#stack}

La tarjeta envía el identificador de la mezcla. La escena lo busca en el catálogo y añade a la pila una ruta como `track/glass`. `NavigationStack::render` dibuja la pantalla activa. El campo de búsqueda toma su clave de ámbito de la entrada del catálogo en la pila.

```rust src/lib.rs
fn stack(model: &Model, window: u64) -> NavigationStack {
    NavigationStack::load(model, window, "night-signal", "discover")
}

fn navigate(model: &mut Model, action: &Action, stack: &mut NavigationStack) -> bool {
    match action.id {
        DETAIL => {
            if let Some(track) = action.item.and_then(tracks::by_id) {
                stack.push(model, format!("track/{}", track.slug));
            }
        }
        LIBRARY if stack.current().route() != "saved" => {
            stack.push(model, "saved");
        }
        HOME => {
            stack.pop_to_root(model);
        }
        BACK => {
            stack.pop(model);
        }
        SAVE => {
            if let Some(track) = action.item.and_then(tracks::by_id) {
                let key = saved_key(action.window, track);
                let next = if model.get(&key) == "yes" { "" } else { "yes" };
                model.set(key, next);
            }
        }
        _ => return false,
    }
    true
}
```

## Guarda por identificador de mezcla {#instance}

Una clave de la pila identifica una visita a la pantalla. Guarda la marca de favorito bajo el identificador de la mezcla en el modelo de la ventana. Así, al abrir de nuevo la pantalla, se lee la misma marca. El ejemplo mantiene la lista en memoria. Para recuperarla al iniciar, guarda los identificadores en un archivo o una base de datos. [Navegación](/es/libraries/routing/) · [Almacenamiento](/es/libraries/storage-options/)

## Quita la mezcla guardada {#exercise}

Abre Glass Tide desde `Saved` y quítala de la lista. Vuelve atrás. La lista de mezclas guardadas debe estar vacía. Elige `Discover` y comprueba que el campo todavía dice `glass`.
