# InnoMask — Android Ilovasi

InnoMask — havo sifatini monitoring qiluvchi Android ilovasi.

## Texnologiya

- **Android WebView** — HTML/CSS/JS asosida
- **Minimum Android versiyasi:** 5.0 (API 21)
- **Target SDK:** Android 14 (API 34)
- **Package:** `com.innomedtech.innomask`

## Loyiha tuzilmasi

```
InnoMask/
├── app/
│   ├── src/main/
│   │   ├── AndroidManifest.xml
│   │   ├── assets/
│   │   │   └── index.html          ← Asosiy ilova (HTML/CSS/JS)
│   │   ├── java/com/innomedtech/innomask/
│   │   │   └── MainActivity.java   ← WebView sozlamalari
│   │   └── res/
│   │       ├── layout/
│   │       │   └── activity_main.xml
│   │       └── values/
│   │           └── styles.xml
│   └── build.gradle
├── build.gradle
├── settings.gradle
└── gradle.properties
```

## Android Studio orqali APK yaratish

1. Android Studio'ni oching
2. `File → Open → InnoMask` papkasini tanlang
3. Gradle sync bo'lishini kuting
4. `Build → Build Bundle(s) / APK(s) → Build APK(s)`
5. APK joyi: `app/build/outputs/apk/debug/app-debug.apk`

## Litsenziya

© 2026 InnoMedTech. Barcha huquqlar himoyalangan.
