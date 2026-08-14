# Kitesa Merga — Creative Portfolio

Fuula tokkotti walitti makame (unified single-page site) — Home + About + Services +
Portfolio + Testimonials + Contact, dabalataanis Admin Login fuula addaa.

## Faayilota

```
kitesa-site/
├── index.html      ← Fuula guddaa (homepage) — hundi tokko keessatti
├── style.css        ← CSS tokko (design token: purple/indigo gradient theme)
├── script.js         ← JS tokko (theme toggle, portfolio filter, forms, animations)
├── login.html        ← Fuula admin login
├── login.css
├── profile.jpg        ← Suuraa kee (hero background + hero portrait lamaanuu keessatti fayyadamame)
└── README.md
```

## Vercel Irratti Host Gochuu (Step by Step)

### Filannoo 1 — Vercel Website irratti (drag & drop, salphaa)

1. **https://vercel.com** deemi, account bilisaa banadhu (GitHub, GitLab, ykn email fayyadamuu dandeessa)
2. Dashboard keessatti **"Add New" → "Project"** tuqi
3. Foolder `kitesa-site` (kan zip file keessaa extract goote) **drag & drop** godhi
4. "Deploy" tuqi — daqiiqaa muraasa keessatti live URL siif kenna (fkn `kitesa-site.vercel.app`)

### Filannoo 2 — Vercel CLI fayyadamuu (terminal irraa)

```bash
npm install -g vercel
cd kitesa-site
vercel login
vercel --prod
```

### Filannoo 3 — GitHub waliin (recommended, updates future-iif salphaa)

1. Foolder kana GitHub repo haaraa keessatti upload godhi
2. Vercel dashboard → "Add New Project" → GitHub repo kee filadhu
3. "Deploy" tuqi — kanaan booda GitHub irratti yeroo `git push` goote hunda, Vercel **ofumaan (auto)** deploy godha

## Yaadannoo

- Faayiloonni hundi **static** waan ta'aniif (backend hin barbaachisu), Vercel salphaatti isaan tajaajila
- Domain maqaa addaa (fkn `kitesamerga.com`) yoo bitte, Vercel dashboard → "Domains" jalatti dabaluu dandeessa
- Contact form-ni ammatti **demo qofa** (dhugaan email hin ergu). Yoo dhugaan ergaa fudhachuu barbaadde, **Formspree** (https://formspree.io — bilisaa, salphaa) ykn **EmailJS** fayyadamuu dandeenya — natti himi, isin waliin walitti hidhuu (integrate) nan yaala.

## Fooyya'iinsa Fuulduraa (Optional)

- Contact form dhugaan email akka ergu (Formspree/EmailJS)
- Domain maqaa dhuunfaa
- Google Analytics dabaluu (namoonni meeqa fuula kee ilaalan hordofuuf)
- SEO fooyyessuu (Open Graph tags — social media irratti share yeroo goone bareedaa akka mul'atuuf)
