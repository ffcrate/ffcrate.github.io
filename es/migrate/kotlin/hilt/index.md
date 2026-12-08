# Dagger / Hilt → FFCrate

Biblioteca · Necesita un adaptador

17,689 GitHub · estrellas Dagger a 2026-12-04. [Fuente del indicador](https://github.com/google/dagger)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `@Module, @Binds, @Qualifier` | Servicios, Rust rasgo o nuevo tipo |
| `@AndroidEntryPoint, @TestInstallIn` | Composición de hosts y proveedores_servicio |

## Porta la función

Traducir módulos/bindings, singletons de alcance y clasificadores en constructores y servicios de tipo. Android Actividad/Service stores platform bridge dependentncies.

### Acoplamientos, alcances y clasificatorios

Reducir la unión a Rust -tipo, y dividir las instancias ambiguas con nuevos tipos. Especifique el área de la aplicación o pantalla.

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

Las instancias de trabajo y prueba se permiten en sus respectivos campos.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Componentes y substituciones de pruebas

El host crea el área de la raíz. La pantalla recibe sólo los puertos deseados, la prueba reemplaza un puerto a través del alcance de la hija.

**Verifica los cambios**

Ejecute la escena con servicio y accesorios inaccesibles.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Echa un vistazo a la anulación de la prueba, error de servicio perdido, alcance de la ventana múltiple, y la actividad recreada.

## Qué admite FFCrate

Las anotaciones y el gráfico Dagger no se compilan automáticamente para Rust .

[Documentación de FFCrate](/es/guides/architecture/) · [Fuente primaria](https://dagger.dev/hilt/)
