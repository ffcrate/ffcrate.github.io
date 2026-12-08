# Koin → FFCrate

Biblioteca · Se puede mover

10,032 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/InsertKoinIO/koin)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `module, single, factory` | Servicios, rasgos y propietarios de la vida útil |
| `main scope, scoped, test module` | provide_servicios y accesorios aislados |

## Porta la función

Comparar un solo/factory/scopio. Usar Services::scope para anular y tus propios diseñadores para fábricas. Una vez, establecer la composición del proceso y las dependencias de prueba.

### Módulos y dependencias de tipo

Coincide la interfaz en Kotlin con el rasgo Rust. Para una fábrica, crear explícitamente un objeto cuando usted construye el alcance deseado.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**Verifica los cambios**

Reemplazar el adaptador en el área de prueba y volver al original.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Casos escobidos y prueba

El área de la pantalla a través de provide_services contiene sólo cambios locales, el resto de los anclajes son heredados.

**Verifica los cambios**

Compruebe que después de salir de la zona, el servicio original devuelve.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Compruebe una instancia diferente para dos ventanas, anule en el árbol de la hija y no bloque cíclico al iniciarse.

## Qué admite FFCrate

El escaneo del coche y el ciclo de vida del contenedor Koin no son portátiles.

[Documentación de FFCrate](/es/guides/architecture/) · [Fuente primaria](https://insert-koin.io/docs/reference/introduction/)
