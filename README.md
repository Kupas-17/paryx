# PARYX – GitHub ile telefona alma

Bu klasör iki yolu da içerir. İkisi de Netlify gerektirmez ve sayfada herhangi bir "powered by" yazısı çıkarmaz.

## A) Telefonda uygulama gibi kullanmak (GitHub Pages) – önerilen, en kolay yol

1. github.com'da hesap aç, **New repository** de, adı `paryx` olsun, **Public** seç. (Ücretsiz planda Pages için depo herkese açık olmalıdır. Verilerin depoda değil, yalnızca telefonunun tarayıcısında durur.)
2. Bu klasörün içindeki her şeyi depoya yükle: **Add file → Upload files**. Gizli `.github` klasörü yüklenmezse B bölümündeki 1. adıma bak.
3. **Settings → Pages → Build and deployment → Source: Deploy from a branch**, **Branch: main**, klasör **/docs** seç ve **Save** de.
4. 1-2 dakika sonra adresin hazır: `https://KULLANICI-ADIN.github.io/paryx/`
5. Telefonda aç ve ana ekrana ekle:
   - **Android (Chrome):** ⋮ menü → *Uygulamayı yükle* ya da *Ana ekrana ekle*.
   - **iPhone (Safari):** Paylaş düğmesi → *Ana Ekrana Ekle*.
6. Eski (Netlify) sürümden veri taşımak için eski uygulamada **Daha → Ayarlar ve yedek → Yedek indir**, yeni adreste **Yedek yükle** kullan. Adresler farklı olduğu için veriler otomatik taşınmaz.

Güncellemek için `docs/` içindeki dosyayı değiştirip kaydet (commit). Telefonda uygulamayı kapatıp aç; güncel görünmezse bir kez daha aç.

## B) Gerçek Android uygulaması (APK) – bilgisayarsız, GitHub'ın sunucusunda derlenir

1. Depoda `.github/workflows/android-apk.yml` dosyası olmalı. Yüklemede görünmediyse **Add file → Create new file** de, ad kutusuna `.github/workflows/android-apk.yml` yaz ve bu klasördeki dosyanın içeriğini yapıştır.
2. **Actions** sekmesi → **Android APK** → **Run workflow**. Derleme 5-10 dakika sürer.
3. Bittiğinde çalışmanın sayfasında **Artifacts → PARYX-apk** dosyasını indir (zip içinden `app-debug.apk` çıkar).
   Daha kolay yol: depoda **Releases → Create a new release**, etiket olarak `v1.0.0` yaz ve yayınla. Akış APK'yı Releases sayfasına koyar, telefondan doğrudan indirilir.
4. Telefonda APK'ya dokun. İlk seferde tarayıcın için "bilinmeyen kaynaklardan yükleme" iznini aç. Play Protect uyarı verebilir, "Yine de yükle" de.

Notlar:
- Bu APK test (debug) imzalıdır; Google Play'e yüklemek için imzalı AAB gerekir.
- İkonlar `assets/` klasöründen üretilir. Bu adım başarısız olursa uygulama varsayılan Capacitor ikonuyla yine derlenir.
- APK'daki veri, tarayıcıdaki (A yolu) veriden ayrıdır. Taşımak için yedek al / yükle.
- Bu akış henüz gerçek bir telefonda denenmedi. İlk derlemede hata çıkarsa Actions sayfasındaki kırmızı adımın günlüğünü paylaş.

## C) Komut satırıyla yüklemek istersen
```
git init -b main
git add .
git commit -m "PARYX"
git remote add origin https://github.com/KULLANICI-ADIN/paryx.git
git push -u origin main
```
