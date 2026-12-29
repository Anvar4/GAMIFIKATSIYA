# IT ARENA: Galaktik Jang

Sinfda real vaqtda oʻynaladigan jamoaviy bilim oʻyini. Ikki jamoa savollarga javob berib, kosmik kemasini kuchaytiradi va raqibga zarba beradi. Oʻqituvchi oʻyinni oʻz panelidan boshqaradi, jang katta ekranda koʻrinadi, oʻquvchilar telefon yoki kompyuterdan qatnashadi.

## Imkoniyatlar

- Xonaga kod yoki QR orqali kirish, oʻquvchidan roʻyxatdan oʻtish talab qilinmaydi
- **5 ta raund**: Bilimlar sinovi, Rasmli ov, Tezlik jangi, Tizimni buz, Galaktik boss
- **5 ta qobiliyat**: qalqon, ikki karra zarba, vaqtni muzlatish, energiya oʻgʻirlash, maslahat skaneri
- Savollar banki: Informatika 9-sinf boʻyicha 117 ta tayyor savol, Excel, CSV va JSON'dan import
- Yakuniy natijalar, mukofotlar va CSV eksport
- Ball va javoblar serverda (PostgreSQL funksiyalarida) hisoblanadi, jadvallar RLS bilan himoyalangan

## Texnologiyalar

React 19, TypeScript, Vite, Tailwind CSS, Framer Motion, Supabase (PostgreSQL, Auth, Realtime, Storage), Vitest, PGlite

## Oʻrnatish

### 1. Kodni yuklab olish

```bash
git clone https://github.com/Anvar4/GAMIFIKATSIYA.git
cd GAMIFIKATSIYA
npm install
```

### 2. Supabase'ni sozlash

1. [supabase.com](https://supabase.com) da yangi loyiha oching.
2. SQL Editor'da `supabase/migrations/` dagi fayllarni nomidagi raqam tartibida ishga tushiring.
3. Tayyor savollar uchun `supabase/seed.sql` ni ishga tushiring.
4. Authentication, Sign In / Providers boʻlimida **Anonymous sign-ins** ni yoqing: oʻquvchilar shu orqali kiradi.

### 3. Muhit oʻzgaruvchilari

`.env.example` dan `.env` nusxa oling va qiymatlarni toʻldiring:

```env
VITE_SUPABASE_URL=https://xxxxxxxxxxxx.supabase.co
VITE_SUPABASE_ANON_KEY=...
```

Bu yerga faqat ommaviy (anon) kalit yoziladi. `service_role` kalitini hech qachon qoʻymang.

### 4. Oʻqituvchi huquqini berish

Authentication, Users boʻlimida oʻqituvchi uchun foydalanuvchi yarating, soʻng SQL Editor'da bajaring:

```sql
select public.promote_to_instructor('teacher@example.com', 'Ism Familiya');
```

### 5. Ishga tushirish

```bash
npm run dev
```

## Sahifalar

| Manzil | Kim uchun |
|---|---|
| `/join` | Oʻquvchi: xona kodi bilan kirish |
| `/teacher` | Oʻqituvchi paneli |
| `/teacher/questions` | Savollar banki |
| `/arena/:roomId` | Katta ekrandagi jang maydoni |

## Buyruqlar

| Buyruq | Vazifasi |
|---|---|
| `npm run build` | Tiplarni tekshiradi va `dist/` ga yigʻadi |
| `npm test` | Barcha testlar |
| `npm run test:db` | Migratsiyalar va oʻyin jarayonini PGlite'da tekshiradi |
| `npm run seed:sql` | Savollar bankidan `seed.sql` yaratadi |
| `npm run template:excel` | Excel shablonini yaratadi (Python va `openpyxl` kerak) |

## Joylashtirish

`netlify.toml` tayyor. Netlify'da repozitoriyni ulang va `VITE_SUPABASE_URL` hamda `VITE_SUPABASE_ANON_KEY` ni muhit oʻzgaruvchilariga qoʻshing.
