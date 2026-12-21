# DJIDALI — sayt

Bir sahifali landing. Statik, build talab qilmaydi.

## Tarkibi
- `index.html` — butun sahifa (CSS, JS, shriftlar ichida)
- `assets/` — logotiplar va fotosuratlar
- `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`
- `404.html`, `robots.txt`, `netlify.toml`

## Menejer tugmasi (Telegram)
Har bir sahifada o‘ng pastki burchakda «Menejerga yozish» tugmasi bor: foydalanuvchi matn yozadi,
«Telegramda yuborish» bosganda `https://t.me/djidaliuz_manager?text=<matn>` ochiladi — xabar
Telegramda oldindan to‘ldirilgan holda chiqadi. Kod `index.html` ichida (`#mgr`, `.mgr-*`),
matnlar — i18n lug‘atidagi `mgr.*` kalitlarida. Jivo olib tashlangan.

## Deploy
Netlify: bu papkani app.netlify.com/drop ga tashlang yoki reponi ulang.
Publish directory: `.` (build buyrug'i kerak emas).

## Domenlar

Asosiy (kanonik): **djidalirosehip.uz**
Sayt 6 ta hostda javob beradi (3 nom + har birida www):

| Host | Holat |
|---|---|
| djidalirosehip.uz | asosiy (canonical, canonical/og:url shu yerda) |
| www.djidalirosehip.uz | 301 → asosiy |
| djidalishipovnik.uz | 301 → asosiy |
| www.djidalishipovnik.uz | 301 → asosiy |
| djidalinamatak.uz | 301 → asosiy |
| www.djidalinamatak.uz | 301 → asosiy |

Netlify'da: asosiyni **primary domain** qilib qo'ying, qolgan 5 tasini **Domain
aliases** sifatida qo'shing (Domain management → Add domain alias). Har bir host
uchun DNS yozuvi va alohida SSL sertifikat kerak — Netlify ularni o'zi chiqaradi.
Alias qo'shilmasa Netlify "Site not found" qaytaradi, `netlify.toml` dagi 301 ishlamaydi.
Cheklov: Netlify bir saytga 50 tagacha alias tavsiya qiladi — 6 tasi bemalol.

Yana bitta domen qo'shish (2 qadam):
1. `netlify.toml` da "редиректы на канонический домен" blokiga apex va www uchun
   ikkita `[[redirects]]` yozuvi qo'shiladi (mavjud juftlikni nusxalab).
2. Netlify → Add domain alias → DNS (A 75.2.60.5 / CNAME <site>.netlify.app).

DNS (registrator — webname.uz), tashqi DNS rejimida:
- apex (`@`) → A `75.2.60.5`  (yoki ALIAS/ANAME → `apex-loadbalancer.netlify.com`)
- `www` → CNAME → `<sayt>.netlify.app`

### Cloudflare Pages (muqobil, bepul, badge yo'q)

Netlify bepul tarifida "Powered by Netlify" badge ko'rsatiladi va uni yashirish
faqat pullik tarifda mumkin. Agar badge kerak bo'lmasa — shu zip'ni
Cloudflare Pages'ga yuklang: bepul, badge yo'q, cheklanmagan trafik,
loyihaga 100 tagacha domen, bepul SSL. `_redirects` va `_headers` fayllari
ikkala platformada ham ishlaydi, o'zgartirish shart emas.

