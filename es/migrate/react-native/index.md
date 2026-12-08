# React Native → FFCrate

Port one screen and verify navigation, keyboard behavior and saved data on iOS and Android.

Give your coding agent [llms.txt](/llms.txt) to start the port from your app's repository.

## Migration examples

- [Render a grouped contact list](/es/migrate/react-native/contact-sections/index.md)
- [Edit an order note](/es/migrate/react-native/draft-form/index.md)
- [Keep a ticket selected in a virtual list](/es/migrate/react-native/feed-list/index.md)
- [Load and render a movie list](/es/migrate/react-native/fetch-movies/index.md)
- [Open an order from a deep link](/es/migrate/react-native/order-deep-link/index.md)
- [Translate text as you type](/es/migrate/react-native/pizza-translator/index.md)
- [Archive a message with a swipe](/es/migrate/react-native/swipe-to-archive/index.md)
- [Tailwind class compatibility](/es/migrate/react-native/tailwind-classes/index.md)
- [Import saved drafts from AsyncStorage](/es/migrate/react-native/transfer-drafts/index.md)

## Record the current screen {#baseline}

Pick a route or workflow in the existing React Native app. Record its inputs, visible states, actions, saved data and where Back takes the user. Use the same test account or fixtures for the port.

- Check the RN version, the lockfile and the FFCrate SDK revision. For Expo include its SDK version, app configuration and config plugins.
- List the imports, native modules, permissions and platform-specific files the route uses. Include calls made by hooks and services.

## Choose where to run the pilot {#comparison}

- **Separate app.** Usar el [mobile host guide](/es/guides/ship/mobile-host/) to build the route with its own test data. This is the shortest path to testing layout, actions and keyboard behavior.
- **Inside the existing app.** Uso [Embedded](/es/api/#ffcrate-brownfield) if the route needs the current app's navigation or services. The iOS or Android host supplies the canvas, forwards input and runs scene commands. Prove focus, input and lifecycle behavior on both hosts before switching traffic.

## Inventory dependencies with the CLI {#plan}

From the FFCrate checkout, pass the path to your React Native workspace. In a monorepo, add `--package apps/mobile` with the path to your app.

```sh
python3 tools/agent/ffcrate-agent migrate ../orders
```

El [migration tool](/es/migrate/tool/) can also generate a Rust pilot for supported JSX and local state. Use the `manual` entries in `migration-report.json` to plan the rest.

## From TextInput to Field {#scene}

`Field` combines the label and multiline editor. `Button` exposes the accessible button role and disabled state. The [full example](/es/migrate/react-native/draft-form/) compares both versions and covers what happens when the user types after saving.

### React Native {#move-view}

[Read the React Native form](/es/migrate/react-native/draft-form/#react-native)

### FFCrate {#move-input}

```rust react_native_order_note.rs
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn order_note(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(String::new);
    let edit = on(ActionKind::Change, |e| draft.set(e, e.action.value.clone()));
    let save = on_press(|e| saved.set(e, draft.get().clone()));
    let can_save = !draft.get().is_empty();
    let status = format!("Saved: {}", saved.get());

    view! {
        <View class="p-4 gap-3 bg-canvas">
            <Field action={edit} label="Note" value={draft.get()} multiline/>
            <Button action={save} label="Save" enabled={can_save}/>
            <Text text={status}/>
        </View>
    }
}
```

## Match the APIs your route uses {#replacement-map}

Open the relevant example above, then check the package pages below for supported features. Keep an adapter for requirements the target host still needs, such as Android FCM or Rive state machines.

## Keep routes, data and native services working {#data}

Keep the existing store identity and compatible signing configuration for an in-place update. Check that the signed candidate can read the app's saved data and session. Verify existing deep links and permissions from a cold start.

Use typed requests for native modules. Test denial and cancellation separately. If two versions of the screen can run during rollout, both need to read the saved data.

## Verify the route before switching {#verification}

Replay the original scenario with the same inputs. Use [FFCrate Testkit](/es/guides/ship/verify/) for deterministic scene checks and native builds for OS behavior. Each example includes its own checks. For an update of a released app, include installation over the existing build and reopening saved data.

## Source references {#references}

- [React Native version upgrade guide](https://reactnative.dev/docs/upgrading) y [community Upgrade Helper](https://react-native-community.github.io/upgrade-helper/) for checking the source version and native template diffs.
- [Callstack's brownfield upgrade walkthrough](https://www.callstack.com/blog/how-to-upgrade-react-native-in-a-brownfield-application) for build configuration and native checks.

## Bibliotecas y herramientas

- [TanStack Query](/es/migrate/react-native/tanstack-query/index.md)
- [Lottie](/es/migrate/react-native/lottie/index.md)
- [Navegación reactiva](/es/migrate/react-native/react-navigation/index.md)
- [Biblioteca de Pruebas de Reacción](/es/migrate/react-native/react-testing-library/index.md)
- [react-native-maps](/es/migrate/react-native/react-native-maps/index.md)
- [React Native Reanimated](/es/migrate/react-native/reanimated/index.md)
- [VisionCamera](/es/migrate/react-native/vision-camera/index.md)
- [Gorhom Bottom Sheet](/es/migrate/react-native/bottom-sheet/index.md)
- [Reactúa la Skia nativa](/es/migrate/react-native/rn-skia/index.md)
- [Reaccionar MMKV nativo](/es/migrate/react-native/mmkv/index.md)
- [NativeWind](/es/migrate/react-native/nativewind/index.md)
- [react-native-svg](/es/migrate/react-native/react-native-svg/index.md)
- [FlashList](/es/migrate/react-native/flashlist/index.md)
- [TanStack Virtual](/es/migrate/react-native/tanstack-virtual/index.md)
- [React Native Gesture Handler](/es/migrate/react-native/gesture-handler/index.md)
- [Controlador de teclado](/es/migrate/react-native/keyboard-controller/index.md)
- [React Render HTML nativo](/es/migrate/react-native/native-html/index.md)
- [react-native-safe-area-context](/es/migrate/react-native/safe-area/index.md)
- [Sentry](/es/migrate/react-native/sentry/index.md)
- [Rive](/es/migrate/react-native/rive/index.md)
- [Reaccionar folletos nativos](/es/migrate/react-native/worklets/index.md)
