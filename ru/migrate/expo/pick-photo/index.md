# Выбор и предпросмотр фото

Перенесите шаг с выбором изображения из урока Expo. Выберите одно фото и покажите его на текущем экране.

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

Отправьте команду выбора и обработайте результат по тому же ID действия. При отмене текущее фото сохраняется. Для предпросмотра возьмите источник, который вернул хост.

В уроке Expo на мобильных включена обрезка. Здесь перенесены выбор и предпросмотр. Если обрезка нужна по сценарию, добавьте отдельное редактирование. Для доступа после перезапуска скопируйте файл в хранилище приложения. При уходе с экрана освободите последний объектный URL в браузере.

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

## Проверка {#verify}

- Выберите фото, отмените следующий выбор, затем замените изображение. Проверяйте предпросмотр после каждого действия.
- Проверьте ошибку выбора на поддерживаемом устройстве. В браузере убедитесь, что после замены старый объектный URL освобождён.

[Expo · Add an image picker](https://docs.expo.dev/tutorial/image-picker/)
