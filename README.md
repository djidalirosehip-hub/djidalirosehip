# DJIDALI — sayt

Bir sahifali landing. Statik, build talab qilmaydi.

## Tarkibi
- `index.html` — butun sahifa (CSS, JS, shriftlar ichida)
- `assets/` — logotiplar va fotosuratlar
- `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`
- `404.html`, `robots.txt`, `netlify.toml`

## Jivo ulash
`index.html` faylida Jivo widget kodi ulangan:
`<script src="//code.jivosite.com/widget/Jg9TTN2z0K" async>`.
Jivo yuklangach, ichki chat paneli avtomatik yashiriladi.

## Deploy
Netlify: bu papkani app.netlify.com/drop ga tashlang yoki reponi ulang.
Publish directory: `.` (build buyrug'i kerak emas).

## Domenlar

Asosiy (kanonik): **djidalirosehip.uz**
Aliaslar (301 → asosiy): djidalishipovnik.uz, djidalinamatak.uz, shuningdek www variantlari.

Netlify: Site settings → Domain management:
1. `djidalirosehip.uz` — primary domain.
2. Qolgan ikkitasini **Domain aliases** sifatida qo'shing (Domain management → Add domain alias).
   Busiz Netlify bu hostlar uchun saytni umuman ko'rsatmaydi.
   Hostlar ulangach `netlify.toml` dagi qoidalar 301 → asosiy domenga yo'naltiradi.
3. har bir domen uchun HTTPS sertifikat avtomatik chiqadi (Let's Encrypt).

DNS (registrator — webname.uz), tashqi DNS rejimida:
- apex (`@`) → A `75.2.60.5`  (yoki ALIAS/ANAME → `apex-loadbalancer.netlify.com`)
- `www` → CNAME → `<sayt>.netlify.app`
