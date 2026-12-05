# ركشة 🛺

لعبة جري سودانية، ملف HTML واحد مع Capacitor 6.

## هيكل المشروع

```
www/index.html        اللعبة كاملة
www/privacy.html      سياسة الخصوصية
assets/               مصادر الأيقونة وشاشة البداية
store/                صور ونصوص صفحة Google Play
.github/workflows/    البناء التلقائي
```

## البناء

كل push على `main` يبني تلقائياً:

- **APK للتجربة:** في كل مرة، من Actions ← آخر تشغيل ← Artifacts ← `rickshaw-debug-apk`
- **AAB موقّع للنشر:** بس لما تضيف أسرار التوقيع

مجلد `android/` ما يترفع على GitHub، لأنه يتولّد من جديد في كل بناء.

## أسرار التوقيع (Settings ← Secrets and variables ← Actions)

```
KEYSTORE_BASE64
KEYSTORE_PASSWORD
KEY_ALIAS
KEY_PASSWORD
```

إنشاء keystore جديد:

```
keytool -genkey -v -keystore rickshaw.jks -alias rickshaw -keyalg RSA -keysize 2048 -validity 10000
```

تحويله لـ base64 (انسخ الناتج في KEYSTORE_BASE64):

```
base64 -w 0 rickshaw.jks
```

احتفظ بملف `rickshaw.jks` وكلمة السر في مكان آمن. إذا ضاعت، ما تقدر تحدّث اللعبة على Google Play.
