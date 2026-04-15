# Namaz Asistanı — Yasal Bilgiler Statik Sitesi

Bu klasör, uygulamanın gizlilik politikası + kullanım koşullarını barındıran **sıfır-JS** bir statik site. GitHub Pages üzerinde ücretsiz yayımlanır, domain gerektirmez.

## Nihai URL (deploy sonrası)

`https://<kullanıcı-adın>.github.io/namaz-asistani-legal/`

Örneğin `kobay` username için:
- `https://kobay.github.io/namaz-asistani-legal/` → hub
- `https://kobay.github.io/namaz-asistani-legal/gizlilik.html` → Play Console'a verilecek URL
- `https://kobay.github.io/namaz-asistani-legal/kosullar.html`

## Deploy — Adım Adım (≈5 dakika)

### 1. GitHub'da yeni **public** repo aç

GitHub'a git → **New repository** → ayarlar:

- **Repository name:** `namaz-asistani-legal`
- **Visibility:** **Public** ✅ (özel repo'da Pages ücretli, public'te ücretsiz)
- Initialize with README, .gitignore, license: **hepsi kapalı** (biz kendi dosyalarımızı atacağız)

"Create repository" bas.

### 2. Bu klasörü standalone git repo yap ve push et

Bu dizindeyken (`legal-site/`):

```bash
cd legal-site
git init -b main
git add .
git commit -m "feat: initial legal site (gizlilik + kosullar)"
git remote add origin https://github.com/<kullanıcı-adın>/namaz-asistani-legal.git
git push -u origin main
```

> `<kullanıcı-adın>` → GitHub kullanıcı adını yaz (küçük harf, genelde).

### 3. GitHub Pages'i aktif et

Repo sayfasında:

**Settings → Pages** →
- **Source:** Deploy from a branch
- **Branch:** `main` / `/ (root)`
- **Save**

30-60 saniye içinde URL hazır. Aynı Pages sayfasında yeşil kutuda görünür.

### 4. URL'i doğrula

Tarayıcıda aç:
- `https://<kullanıcı-adın>.github.io/namaz-asistani-legal/gizlilik.html`

Dark tema + gold vurgulu sayfayı görmelisin.

### 5. Play Console formuna yapıştır

Play Console → **App Content → Privacy Policy** → URL kutusuna yapıştır:
```
https://<kullanıcı-adın>.github.io/namaz-asistani-legal/gizlilik.html
```

## Güncelleme

İçerik değişirse (email, yeni servis, yeni madde):

1. `mobile/app/gizlilik.tsx` veya `mobile/app/kosullar.tsx`'i güncelle
2. Aynı değişikliği `legal-site/gizlilik.html` / `kosullar.html`'e yansıt
3. `legal-site/` içindeyken:
   ```bash
   cd legal-site
   git add .
   git commit -m "docs: update privacy policy"
   git push
   ```
4. Pages 1-2 dakikada yenilenir

## Teknik

- Framework yok, pure HTML + CSS
- `.nojekyll` ile Jekyll processing kapalı (daha hızlı build)
- Sistem fontu fallback'i (Inter bulamazsa SF Pro / Segoe UI / Roboto)
- Mobile-first, 768px breakpoint
- Dark mode sabit (`#000000` arkaplan, `#fbbf24` vurgu) — uygulamanın temasıyla tutarlı
- `theme-color` meta tag ile browser address bar siyah

## Content parity

Uygulamadaki (`mobile/app/gizlilik.tsx`, `mobile/app/kosullar.tsx`) içerikle **bire bir** aynı kalmalı. Play Store incelemesi, app içi metin ile web URL'inin uyumunu talep edebilir.
