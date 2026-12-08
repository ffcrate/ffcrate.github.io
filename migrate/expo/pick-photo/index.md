# Choose and preview a photo

Port the image picker exercise from Expo's official tutorial. Choose one photo and show it on the current screen.

## Expo {#upstream}

```tsx PickPhoto.tsx
import { useState } from "react";
import { Button, Image, Text, View } from "react-native";
import * as ImagePicker from "expo-image-picker";

export function PickPhoto() {
  const [source, setSource] = useState("");
  const [error, setError] = useState("");
  async function choose() {
    try {
      const result = await ImagePicker.launchImageLibraryAsync({
        mediaTypes: ["images"],
      });
      if (!result.canceled) {
        setSource(result.assets[0].uri);
        setError("");
      }
    } catch (error) {
      setError(String(error));
    }
  }
  return (
    <View>
      {source
        ? <Image source={{ uri: source }} accessibilityLabel="Selected photo"
            resizeMode="contain" style={{ width: 224, height: 160 }} />
        : <Text>No photo selected</Text>}
      <Button title="Choose a photo" onPress={choose} />
      {error ? <Text>{error}</Text> : null}
    </View>
  );
}
```

## FFCrate {#ffcrate}

Send a picker command and handle the result under the same action ID. Cancellation leaves the photo intact. Use the source returned by the host for immediate preview.

The Expo lesson also enables cropping on mobile. Here the scope is selection and preview. Add an editing step if the original workflow depends on cropping. Copy the file to app storage if it needs to survive restart. Release the last browser object URL when leaving the screen.

```rust pick_photo.rs
use ffcrate::{ActionKind::*, Node, PhotoPicker, WindowCommand, component, hooks::Scope, view};

#[component]
fn pick_photo(cx: &mut Scope<'_>) -> Node {
    let source = use_state(String::new);
    let error = use_state(String::new);
    let picked = on([FilesSelected, TaskFailed], |e| {
        if e.action.kind == TaskFailed {
            error.set(e, e.action.value.clone());
        } else if let Some(photo) = e.action.selected_files().into_iter().next() {
            if source.get().starts_with("blob:") {
                e.commands
                    .push(WindowCommand::ReleaseFile(source.get().clone()));
            }
            source.set(e, photo.source);
            error.set(e, String::new());
        }
    });
    let choose = on_press(|e| {
        e.commands.push(WindowCommand::ChoosePhotos {
            action: picked,
            picker: PhotoPicker::new("Choose a photo"),
        })
    });
    view! {
        <View>
            {if source.get().is_empty() {
                <Text text="No photo selected"/>
            } else {
                <Image src={source.get()} accessible_name="Selected photo" class="object-contain w-56 h-40"/>
            }}
            <Button action={choose} label="Choose a photo"/>
            {if !error.get().is_empty() { <Text text={error.get()}/> }}
        </View>
    }
}
```

## Verification {#verify}

- Select a photo, cancel the next selection and then choose a replacement. Check the preview after each step.
- Try a picker error on a supported host. On Web, verify that replacing a photo releases its previous object URL.

[Expo · Add an image picker](https://docs.expo.dev/tutorial/image-picker/)
