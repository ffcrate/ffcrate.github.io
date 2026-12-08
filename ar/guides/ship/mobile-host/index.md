# اختبر تخطيط الهاتف والإدخال الأصلي

جرّب المشغّل المصغّر في المتصفح، ثم اختبر لوحة مفاتيح النظام والتنقّل في Storybook الأصلي.

[التحقق من صحة السفن واستعراضها العام](/ar/guides/ship/index.md)

## تحقق من تصميم الاتفاق {#preview}

بدّل بين ملفّي iOS وAndroid في المثال المكتمل. شغّل مقطوعة، ومرّر المكتبة وافتح Glass Tide. يظهر الغلاف فوق النص، وتظهر البطاقات في صفوف، ويبقى المشغّل أسفل منطقة التمرير. [Night Signal preview](/ar/guides/start/playback/#preview)

## أطلقوا سراح السكان الأصليين Storybook {#native}

على macOS، ثبّت Xcode وهدف Rust الموافق لمعمارية المحاكي. شغّل المحاكي وتحقّق منه باستخدام `xcrun simctl list devices booted`. [التشغيل في المحاكي](https://developer.apple.com/documentation/xcode/running-your-app-in-simulator-or-on-a-device)

```sh
ios_app=$(./scripts/build-mobile-storybook.sh ios)
xcrun simctl install booted "$ios_app"
xcrun simctl launch --terminate-running-process booted local.factory.ffcrate.storybook
```

لنظام Android، ثبّت JDK ومنصّة SDK وأدوات البناء وNDK 27.1.12297006. اضبط `ANDROID_SDK_ROOT`، واضبط `ANDROID_NDK_HOME` إذا كان NDK في مجلد خاص. اعثر على الرقم التسلسلي للمحاكي باستخدام `adb devices` واستبدل `ANDROID_SERIAL` به أدناه. على محاكي Intel، اضبط `FFCRATE_ANDROID_ABI=x86_64` قبل البناء. [جسر تصحيح Android](https://developer.android.com/tools/adb)

```sh
android_apk=$(./scripts/build-mobile-storybook.sh android)
adb -s ANDROID_SERIAL install -r "$android_apk"
adb -s ANDROID_SERIAL shell am start -W -n local.factory.ffcrate.storybook/dev.ffcrate.MobileActivity
```

يتضمّن Night Signal مدخلًا لسطح المكتب. لاختبارات الهاتف، افتح `Navigation` في Storybook الأصلي لاختبار الرجوع في النظام، أو `Chat composer` لاختبار التركيز ولوحة المفاتيح على الشاشة. [دليل مضيف متنقل](/ar/guides/web/#mobile)

## تحقق من تفاعل النظام {#check}

في `Chat composer`، ضع التركيز في الحقل السفلي ودوّر الجهاز مع بقاء لوحة المفاتيح مفتوحة. تأكّد من رؤية ما تكتبه. على Android، اضغط على الرجوع ولاحظ كيف تُغلق لوحة المفاتيح. إذا نقلت Night Signal نفسه، فاختبر أيضًا المناطق الآمنة ومقاطعة الصوت وقارئ الشاشة.
