# Transfer utility

Make a plan for the original workspace and assemble a pilot from supported JSX components.

## Repository inventory

Run a command from the root of the SDK. It outputs JSON with packets, ecosystems, and links to the migrations of the identified dependencies. For the monorepository, pass the root folder. You can select the desired package in a relative way.

```sh
tools/agent/ffcrate-agent migrate ../orders
tools/agent/ffcrate-agent migrate ../orders --package apps/mobile
```

## Pilot generation

To read JSX, you need TypeScript and Node.js. The utility takes the installed TypeScript from workspace or takes a path through `--typescript`The team creates a new Cargo workspace outside the original folder, with a separate application for each package with the transferred components.

```sh
tools/agent/ffcrate-agent migrate ../orders --out ../orders-ffcrate
cd ../orders-ffcrate
cargo check --offline --workspace
```

## What is automatically transferred

The simple exported components of React, React Native, Next.js and Expo are transferred. The scalar props from the destructured argument become Rust-structure fields, the pilot shows them with test values. Text, headers, containers, simple numerical indentations and sizes, buttons and controlled text fields are supported. `useState` It's carried over for strings, logical values, and integers, and the actions have to change one local state, and the taps and inputs retain the corresponding operations, and the available field name becomes its signature.

## What to carry on the report

in `migration-report.json` For the transferred component, the source and generated files are indicated. `manual` Continue to the appropriate guides for routes, CSS, server code, effects and user components. Before switching the route, compare one scene in the source application and in the pilot for the same input data.
