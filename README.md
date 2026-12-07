# 🏰 AR Qal'a Himoyasi — WebXR AR Tower Defense o'yini

«Virtual va kengaytirilgan reallik (VR/AR)» fani, 2-amaliy topshiriq.
Janr: **mudofaa (tower defense)**. Vosita: **WebXR Device API + three.js** (brauzerda ishlaydi, Unity shart emas).

## Tezkor ishga tushirish (shu repozitoriy uchun)

1. **Repozitoriyni ochiq qiling:** Settings → General → pastda *Danger Zone* → *Change visibility* → **Public**. (Bepul akkauntda GitHub Pages faqat ochiq repozitoriyda ishlaydi.)
2. **GitHub Pages'ni yoqing:** Settings → Pages → *Source: Deploy from a branch* → Branch: **main**, papka: **/ (root)** → Save.
3. 1–2 daqiqadan keyin o'yin ochiladi: **https://kholiyorov.github.io/ar-qala-himoyasi/**
4. **APK:** *Releases* bo'limidagi `apk-latest` → `AR-Qala-Himoyasi.apk`. Har bir push'da GitHub Actions uni qaytadan yig'adi (`.github/workflows/android-apk.yml`).

APK — Trusted Web Activity: ilova o'yinni yuqoridagi manzildan Chrome orqali ochadi, shuning uchun WebXR AR ilova ichida ham ishlaydi. 2–3-qadamlar bajarilmaguncha ilova «404» sahifasini ko'rsatadi.

## Fayllar

| Fayl | Vazifasi |
|---|---|
| `index.html` | Butun o'yin: interfeys (HTML/CSS) va o'yin mantig'i (JavaScript + three.js) |
| `manifest.webmanifest` | PWA manifest — o'yinni telefonga ilova sifatida o'rnatish va APK yasash uchun |
| `sw.js` | Service worker — fayllarni keshlaydi |
| `icons/` | Ilova ikonkalari (192 va 512 px) |
| `android/` | APK uchun Android loyihasi (Trusted Web Activity) |
| `.github/workflows/android-apk.yml` | APK'ni avtomatik yig'ib, Releases'ga joylaydigan jarayon |

## Talablar

* **AR rejimi:** ARCore'ni qo'llab-quvvatlaydigan Android telefon + **Google Chrome** + **Google Play Services for AR** (Play Market'dan o'rnatiladi).
* Sahifa **HTTPS** orqali ochilishi shart (WebXR oddiy `http://` da ishlamaydi). `localhost` istisno.
* **Demo rejimi** (AR'siz) istalgan kompyuter yoki telefon brauzerida ishlaydi — sinash va o'qituvchiga ko'rsatish uchun qulay.
* iPhone'dagi Safari hozircha WebXR AR'ni qo'llab-quvvatlamaydi — iPhone'da demo rejimi ochiladi.

## 1. Internetga joylash (bepul, 5 daqiqa) — GitHub Pages

1. github.com'da akkaunt oching va **New repository** → nomi masalan `ar-qala` → **Public** → Create.
2. **Add file → Upload files** orqali papkadagi barcha fayllarni (`index.html`, `manifest.webmanifest`, `sw.js`, `icons` papkasi) yuklang → **Commit changes**.
3. **Settings → Pages → Branch: main / root → Save**.
4. 1–2 daqiqadan keyin o'yin manzili: `https://<login>.github.io/ar-qala/`

Muqobil: **Netlify Drop** (app.netlify.com/drop) — papkani sudrab tashlasangiz, darhol HTTPS havola beradi.

## 2. Telefonda o'ynash

1. Android telefonda Chrome orqali yuqoridagi havolani oching.
2. Bosh menyuda «✅ Qurilmangiz AR ni qo'llab-quvvatlaydi» yozuvi chiqishi kerak.
3. **O'ynash → AR rejimi → 1-daraja ▶**. Kameraga ruxsat bering.
4. Telefonni pol yoki stol ustida sekin harakatlantiring → oq halqa va sariq ramka chiqqach ekranga teging.
5. Minoralarni quring va **▶ Boshlash** ni bosing.

Kompyuterda sinash uchun: papkada `python -m http.server 8000` → brauzerda `http://localhost:8000` → **Demo** rejimi.

## 3. APK yasash (Android ilova) — boshqa usul

O'yin PWA bo'lgani uchun undan APK yasash mumkin (Trusted Web Activity — ilova ichida Chrome ishlaydi, shuning uchun AR ham ishlaydi):

1. O'yinni GitHub Pages'ga joylang (1-bo'lim).
2. **pwabuilder.com** saytiga kiring → o'yin havolasini kiriting → **Start**.
3. **Package for stores → Android → Generate Package** → zip yuklab olinadi.
4. Zip ichidagi `.apk` faylni telefonga o'tkazib o'rnating (Sozlamalarda «noma'lum manbalardan o'rnatish»ga ruxsat bering).

## 4. Skrinshotlar va video (topshirish uchun)

* **5–7 ta skrinshot** — telefonning o'z skrinshot funksiyasi bilan oling (quvvat + ovozni pasaytirish tugmasi). Shunda kamera tasviri ham tushadi. Tavsiya etilgan kadrlar: bosh menyu, daraja tanlash, sirtni skanerlash (oq halqa), joylashtirilgan maydon, o'yin jarayoni (minoralar otayotgan payt), kuchaytirilgan minora / Dev hujumi, natija ekrani.
* O'yin ichidagi **📷 Skrinshotni saqlash** tugmasi natija kartasini PNG qilib saqlaydi (o'yin maydoni rasmi + ball, vaqt, yulduzlar).
* **Video (2–3 daqiqa)** — Android'ning «Ekranni yozib olish» funksiyasi (yuqoridan pastga suring → Screen record). Ssenariy hisobotda berilgan.

## Muammolar

| Belgi | Yechim |
|---|---|
| «AR mavjud emas» | Chrome'ni yangilang, Google Play Services for AR o'rnating, sahifa HTTPS orqali ochilganini tekshiring |
| Halqa chiqmayapti | Yorug'roq joy toping, naqshli sirt (gilam, yog'och stol) yaxshi aniqlanadi; oq yaltiroq stol yomon aniqlanadi |
| Maydon juda katta/kichik | Sozlamalar → O'yin maydoni o'lchami |
| Sekin ishlayapti | Sozlamalar → Soyalarni o'chiring |
