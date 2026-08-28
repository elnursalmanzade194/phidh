# Uduş.az — sayt maketi

Bu, statik bir HTML saytdır (backend server-ə ehtiyac yoxdur), qeydiyyat formasının
verilənləri isə Supabase-ə yazılır.

## Fayllar

- `index.html` — bütün sayt (HTML + CSS + JS bir faylda)
- `config.js` — Supabase bağlantı ayarları (URL + anon key) — **bunu doldurmalısınız**
- `supabase/schema.sql` — qeydiyyat cədvəlini yaradan SQL

## Şifrə haqqında (vacib)

Qeydiyyat formasındakı **şifrə sahəsi Supabase-ə göndərilmir**. Bunun səbəbi: şifrələr
heç vaxt açıq mətn şəklində saxlanılmamalı və sayt sahibi tərəfindən oxuna bilməməlidir —
istifadəçilərin çoxu eyni şifrəni email/bank hesablarında da işlədir, ona görə bu, həm
onların, həm də sizin hüquqi məsuliyyətiniz baxımından risklidir.

Əgər real giriş sistemi (istifadəçi öz şifrəsi ilə daxil ola bilsin) lazımdırsa,
Supabase Auth (`supabase.auth.signUp(...)`) istifadə edin — bu, şifrəni təhlükəsiz
(hash olunmuş) saxlayır və heç kim, sayt sahibi də daxil olmaqla, açıq şəkildə görə bilməz.
Bu, ayrı bir addımdır, hazırkı kod bunu etmir.

## 1-ci addım: Supabase quraşdırılması

1. [supabase.com](https://supabase.com) saytında pulsuz hesab açıb yeni layihə yaradın.
2. Sol menyudan **SQL Editor**-a keçin, `supabase/schema.sql` faylının içindəkiləri
   kopyalayıb işə salın (bu, `registrations` cədvəlini yaradır və təhlükəsizlik
   qaydalarını (RLS) aktivləşdirir).
3. **Project Settings → API** bölməsinə keçin, aşağıdakı iki dəyəri kopyalayın:
   - **Project URL**
   - **anon public** key (bu, `service_role` key deyil — ona toxunmayın)
4. `config.js` faylını açıb bu iki dəyəri yerləşdirin:
   ```js
   window.SUPABASE_URL = 'https://xxxxxxxx.supabase.co';
   window.SUPABASE_ANON_KEY = 'eyJhbGciOi...';
   ```

## 2-ci addım: GitHub-a yükləmə

1. [github.com/elnursalmanzade194/phidh](https://github.com/elnursalmanzade194/phidh)
   repo-sunu açın.
2. **Add file → Upload files** düyməsinə basın.
3. Bu qovluqdakı 4 faylı sürükləyib buraxın: `index.html`, `config.js`,
   `supabase/schema.sql`, `README.md` (SQL faylı üçün əvvəlcə `supabase` adlı
   qovluq yaratmaq istəsəniz, fayl adını `supabase/schema.sql` yazaraq yükləyə bilərsiniz).
4. **Commit changes** ilə təsdiqləyin.

## 3-cü addım: Vercel ilə yayımlama

1. [vercel.com](https://vercel.com)-da GitHub hesabınızla daxil olun.
2. **Add New → Project** seçin, `phidh` repo-sunu tapıb **Import** edin.
3. Bu sadə statik sayt olduğu üçün heç bir build ayarı lazım deyil — "Framework
   Preset: Other" seçib birbaşa **Deploy** düyməsinə basa bilərsiniz.
4. Bir neçə saniyə sonra Vercel sizə `https://phidh.vercel.app` (və ya bənzər) linki verəcək.

## Qeydiyyatları necə görəcəksiniz

Supabase Dashboard → **Table Editor → registrations** cədvəlinə daxil olun. Hər
qeydiyyatdan keçən istifadəçinin adı, əlaqə üsulu (telefon/e-poçt) və müvafiq dəyəri
orada real vaxtda görünəcək.

## Qeyd

Sayt hazırda tam nümayiş məqsədli maketdir: ödəniş, canlı yayım, bilet yoxlama kimi
funksiyalar vizual olaraq işləyir, amma real backend/ödəniş inteqrasiyası yoxdur.
Bunları real xidmətlərə (ödəniş provayderi, real sport data API-si və s.) qoşmaq
ayrı layihə tələb edir.
