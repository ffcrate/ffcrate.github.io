# تحديثات OTA

افحص مرايا HTTPS وثبّت أحدث إصدار متوافق بعد التحقّق من توقيع الحزمة.

منابر - macOS Windows

يفحص المحدّث فهرس الإصدار الموقّع وتوافق الحزمة وبصمة الملف. انشر الفهرس والحزمة عبر GitHub Releases أو GitHub Pages أو مرآة HTTPS أخرى.

يثبّت محدّث سطح المكتب حزمة كاملة موقّعة للنظام. الصيغ المدعومة هي PKG لنظام macOS وMSIX لنظام Windows.

## البدء السريع

macOS أو Windows · من جذور المستودع

```sh
cargo run --locked --offline -p ffcrate-gallery
```

في التحديثات، انقر فوق التحقق من التحديثات، ثم تنزيل والتحقق منها.وضع الاختبار المدمج يراقب التوقيع على الرف المحلي.

## JSX

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let checked = use_state(|| false);
    let check = on_press(|e| checked.update(e, |value| !value));
    let mirrors = [
        ("Primary", None),
        ("Mirror 1", Some([1, 3, 0])),
        ("Mirror 2", Some([1, 10, 0])),
    ];
    let installed = [1, 2, 0];
    let result = mirrors
        .iter()
        .filter_map(|(name, version)| version.filter(|v| *v > installed).map(|v| (name, v)))
        .max_by_key(|(_, version)| *version);
    let status = match result {
        Some((mirror, [major, minor, patch])) if *checked.get() => {
            format!("{major}.{minor}.{patch} · {mirror}")
        }
        _ => String::from("Installed 1.2.0"),
    };

    view! {
        <Column gap={8.0}>
            <Text text={status} color_role={ColorRole::Positive}/>
            <Text wrap={true} text="Primary source unavailable · two mirrors"/>
            <Button key={check} action={check} label="Compare versions"/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let checked = use_state(|| false);
    let check = on_press(|e| checked.update(e, |value| !value));
    let mirrors = [
        ("Primary", None),
        ("Mirror 1", Some([1, 3, 0])),
        ("Mirror 2", Some([1, 10, 0])),
    ];
    let installed = [1, 2, 0];
    let result = mirrors
        .iter()
        .filter_map(|(name, version)| version.filter(|v| *v > installed).map(|v| (name, v)))
        .max_by_key(|(_, version)| *version);
    let status = match result {
        Some((mirror, [major, minor, patch])) if *checked.get() => {
            format!("{major}.{minor}.{patch} · {mirror}")
        }
        _ => String::from("Installed 1.2.0"),
    };

    view! {
        <Column gap={8.0}>
            <Text text={status}/>
            <Button key={check} action={check} label="Check fixture"/>
        </Column>
    }
}
```

## Rust API

### إعداد وتأكيد

- [`Config`](/api/rust/ffcrate/ota/struct.Config.html) App, channel, version, mirrors and fixed key.
- [`Updater::check`](/api/rust/ffcrate/ota/struct.Updater.html#method.check) - يدقق الفهارس ويختار النسخة.
- [`Check`](/api/rust/ffcrate/ota/struct.Check.html) Mirror results and a compatible offer.
- [`Version`](/api/rust/ffcrate/ota/struct.Version.html) - Comparable version of the release.

### حزمة وتثبيت

- [`Offer::stage`](/api/rust/ffcrate/ota/struct.Offer.html#method.stage) يُحمّلُ الرزمةَ ويُدقّقُ البياناتَ المُوقّعةَ.
- [`stage_offline`](/api/rust/ffcrate/ota/fn.stage_offline.html) - يَتحقّقُ رزمةَ النسيجِ المُركّبةِ المرفقةَ بالفعل.
- [`StagedUpdate`](/api/rust/ffcrate/ota/struct.StagedUpdate.html) تم فحص الطرد قبل تركيب النظام.
- [`InstallProgress`](/api/rust/ffcrate/ota/enum.InstallProgress.html) - Installation steps that can be shown in UI.

## القيود

- macOS تثبيت نظام PKG، Windows السجل MSIX.التوقيع OTA وتوقيع حزمة التثبيت الأصلية يشارك في مختلف الفحوصات.
