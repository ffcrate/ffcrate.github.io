# Transferencia de servicios

Haga un plan para el espacio de trabajo original y ensambla un piloto de componentes JSX compatibles.

## Inventario de depósitos

Ejecute un comando desde la raíz de la SDK. Produce JSON con paquetes, ecosistemas y enlaces a las migraciones de las dependencias identificadas. Para el monórepositorio, pase la carpeta raíz. Puede seleccionar el paquete deseado de una manera relativa.

```sh
tools/agent/ffcrate-agent migrate ../orders
tools/agent/ffcrate-agent migrate ../orders --package apps/mobile
```

## Generación piloto

Para leer JSX , usted necesita TipoScript y Node.js . La utilidad toma el TipoScript instalado del espacio de trabajo o toma un camino a través de `--typescript` El equipo crea un nuevo espacio de trabajo Cargo fuera de la carpeta original, con una aplicación separada para cada paquete con los componentes transferidos.

```sh
tools/agent/ffcrate-agent migrate ../orders --out ../orders-ffcrate
cd ../orders-ffcrate
cargo check --offline --workspace
```

## Lo que se transfiere automáticamente

Los componentes simples exportados de React, React Native, Next.js y Expo son transferidos. Los propulsores de escalar del argumento destructor se convierten en Rust- campos de estructura, el piloto los muestra con valores de prueba. Texto, cabeceras, contenedores, simples indentaciones numéricas y tamaños, botones y campos de texto controlados son soportados. `useState` Se lleva a cabo para cadenas, valores lógicos e enteros, y las acciones tienen que cambiar un estado local, y los grifos y los insumos conservan las operaciones correspondientes, y el nombre de campo disponible se convierte en su firma.

## Qué llevar a cabo el informe

en `migration-report.json` Para el componente transferido, se indica la fuente y los archivos generados. `manual` Continúe con las guías apropiadas para las rutas, CSS, código servidor, efectos y componentes del usuario. Antes de cambiar la ruta, compare una escena en la aplicación fuente y en el piloto para los mismos datos de entrada.
