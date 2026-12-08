# Prueba la búsqueda, la navegación y la reproducción

Ejecuta la escena con Testkit y luego comprueba el sonido y el teclado en la aplicación abierta.

[Verificar y enviar una visión general](/es/guides/ship/index.md)

## Ejecute las pruebas de comportamiento {#run}

```sh
cargo test --locked --offline -p ffcrate-night-signal --test listening_flow
```

Las pruebas buscan por artista, guardan una mezcla y comprueban que al volver se conserva la consulta. Una prueba con dimensiones de teléfono verifica que el reproductor siga accesible. La prueba de audio envía una respuesta de estado antigua después de cambiar de pista y comprueba que la nueva siga seleccionada.

```rust tests/listening_flow.rs
#[test]
fn keeps_the_query_on_back_and_saves_the_correct_mix() {
    let mut app = host(Lesson::Playback, 850.0, 680.0);
    search(&mut app, "glass");
    press(&mut app, "Open Glass Tide");
    press(&mut app, "Save mix");
    press(&mut app, "Go back");
    let field = app
        .find(AccessibleRole::TextField, "Search tracks")
        .unwrap();
    assert_eq!(field.value, "glass");
    press(&mut app, "Saved");
    assert!(app.find(AccessibleRole::Button, "Open Glass Tide").is_ok());
    assert!(app.find(AccessibleRole::Button, "Open Blue Hour").is_err());
}
```

## Usar el teclado {#keyboard}

Usa Tab y Enter para llegar a `Search tracks` en la aplicación terminada. Filtra la lista, abre una mezcla y guárdala. Elige `Back` y comprueba que la consulta sigue y que se aprecia dónde queda el foco al pulsar Tab. Desde `Saved`, llega con Tab hasta los botones del reproductor. [Testkit](/es/api/#ffcrate-testkit) · [Guía de teclado de WCAG](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html)

## Escucha en el dispositivo de destino {#audio}

Reproduce Relay at Dusk en el escritorio o en la vista previa del navegador. Comprueba que suena y que el tiempo avanza. Ponlo en pausa, confirma que se detiene el sonido y pasa a la siguiente mezcla. Así pruebas la escena, el decodificador y la salida de audio del dispositivo. [DevTools](/es/libraries/devtools/)
