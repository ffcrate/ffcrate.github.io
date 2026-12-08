# ابنِ إصدار سطح المكتب

ابنِ Night Signal مع الأغلفة والصوت، ثم افحص اعتماديات المنصّة المستهدفة للإصدار.

[التحقق من صحة السفن واستعراضها العام](/ar/guides/ship/index.md)

## البناء والإطلاق {#build}

```sh
cargo build --locked --offline --release -p ffcrate-night-signal --no-default-features --features desktop --bin night-signal
```

شغّل `target/release/night-signal` على macOS أو `target\release\night-signal.exe` على Windows. يفتح التطبيق المكتمل عند التشغيل من دون وسيطات. يتضمّن الملف التنفيذي الأغلفة والصوت ويستخرجهما عند البدء إلى مجلد مؤقت لاستخدام واجهات الوسائط في النظام. يُحذف المجلد عند الخروج العادي.

## افحص اعتماديات الإصدار {#graph}

```sh
cargo tree --locked --offline -p ffcrate-night-signal --no-default-features --features desktop -e normal,build
```

يفترض أن تشير اعتماديات التشغيل والبناء إلى حزم مساحة العمل. Testkit اعتمادية تطوير. مرّر `--target` لاختيار جهاز تثبيت الإصدار. [مخطّطات اعتماديات Cargo](https://doc.rust-lang.org/cargo/commands/cargo-tree.html)

## جهّز الحزمة للتوزيع {#package}

اختبر الملف التنفيذي المحلي أولًا. ثم عيّن معرّف حزمة ثابتًا للتطبيق، واختر مثبّتًا أو حزمة محمولة، ووقّع ما ستوزّعه. على جهاز نظيف، اختبر التثبيت وتشغيل مقطوعة والخروج والتحديث. [الإصدارات والتأشيرات](/ar/guides/delivery/) · [التعبئة](/ar/libraries/pack/)
