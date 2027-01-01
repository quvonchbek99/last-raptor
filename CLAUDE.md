# Last Raptor (yuklab olish sahifasi)

FPV dron o'yinining Android sinov versiyasi uchun sahifa. Bu repoda o'yinning kodi yo'q, faqat sahifa bor.
Manzil: https://quvonchbek99.github.io/last-raptor/

## Fayllar
- `index.html` — yuklab olish sahifasi (versiya, hajm, SHA-256, mualliflar)
- `maxfiylik.html` — maxfiylik siyosati (ingliz, rus, o'zbek)
- `img/` — rasmlar
- `.github/workflows/reliz.yml` — APK'ni GitHub Releases'ga qo'yadi

## Yangi versiya qanday chiqadi
`apk-parts` tarmog'iga push bo'lganda workflow APK bo'laklarini yig'adi, SHA-256 ni tekshiradi va yangi reliz ochadi.
Sahifadagi tugma eng so'nggi relizni yuklaydi. Shuning uchun relizdan keyin `index.html` dagi
versiya, hajm va SHA-256 ni ham yangi APK'ga moslab yangilash kerak.

## Muhim qoidalar
- 3D modellar mualliflari va litsenziyalari ro'yxatini o'chirma yoki qisqartirma.
- `apk-parts` ga push = hammaga ochiq reliz. Egasining ruxsatisiz qilma.
- O'yin imkoniyati o'zgarsa, `index.html` va `maxfiylik.html` bir-biriga zid bo'lmasin.
- Yig'ish buyrug'i yo'q: sahifani brauzerda ochib ko'rish yetarli.

## Hech qachon
- Parol, API kalit, token yoki o'quvchilarning shaxsiy ma'lumotini faylga yozma: repo ochiq.
- Egasi aniq «ha» demaguncha push, deploy yoki nashr qilma. Avval nima o'zgarganini sodda tilda ayt.

## Muloqot
Egasi dasturchi emas, o'qituvchi. O'zbek tilida (lotin), sodda va qisqa yoz.
