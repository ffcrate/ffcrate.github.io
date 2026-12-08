# בדקו פריסת טלפון וקלט מקומי

נסו את הנגן הקטן בדפדפן, ואז בדקו את מקלדת המערכת והניווט ב־Storybook המקורי.

[בדיקת וסקירה של הספינה](/he/guides/ship/index.md)

## בדוק את הפריסה הקומפקטית {#preview}

בדוגמה המלאה עברו בין פרופילי iOS ו־Android. נגנו מיקס, גללו בקטלוג ופתחו את Glass Tide. התמונה מופיעה מעל הטקסט, הכרטיסים מסודרים בשורות והנגן נשאר מתחת לאזור הגלילה. [תגית: Night Signal](/he/guides/start/playback/#preview)

## עקבו אחרי Storybook {#native}

ב־macOS התקינו Xcode ואת יעד Rust לארכיטקטורת הסימולטור. הפעילו אותו ובדקו שהוא רץ באמצעות `xcrun simctl list devices booted`. [הרצה בסימולטור](https://developer.apple.com/documentation/xcode/running-your-app-in-simulator-or-on-a-device)

```sh
ios_app=$(./scripts/build-mobile-storybook.sh ios)
xcrun simctl install booted "$ios_app"
xcrun simctl launch --terminate-running-process booted local.factory.ffcrate.storybook
```

ל־Android התקינו JDK, את פלטפורמת וכלי הבנייה של ה־SDK ואת NDK 27.1.12297006. הגדירו `ANDROID_SDK_ROOT`. אם ה־NDK בתיקייה מותאמת, הגדירו גם `ANDROID_NDK_HOME`. מצאו את מזהה האמולטור בעזרת `adb devices` והחליפו בו את `ANDROID_SERIAL` בפקודה למטה. לאמולטור של Intel, הגדירו `FFCRATE_ANDROID_ABI=x86_64` לפני הבנייה. [גשר ניפוי השגיאות של Android](https://developer.android.com/tools/adb)

```sh
android_apk=$(./scripts/build-mobile-storybook.sh android)
adb -s ANDROID_SERIAL install -r "$android_apk"
adb -s ANDROID_SERIAL shell am start -W -n local.factory.ffcrate.storybook/dev.ffcrate.MobileActivity
```

ל־Night Signal יש נקודת כניסה למחשב. בבדיקות מובייל, פתחו `Navigation` ב־Storybook המקורי לבדיקת פעולת החזרה של המערכת, או `Chat composer` לבדיקת מיקוד ומקלדת על המסך. [מדריך מוביל](/he/guides/web/#mobile)

## בדוק אינטראקציה במערכת {#check}

ב־`Chat composer` מקדו את שדה הקלט התחתון וסובבו את המכשיר כשהמקלדת פתוחה. בדקו שאתם עדיין רואים מה שאתם מקלידים. ב־Android לחצו על חזרה ובדקו איך המקלדת נסגרת. אם אתם מסבים את Night Signal עצמו, בדקו גם אזורים בטוחים, קטיעה של השמע וקורא המסך של המערכת.
