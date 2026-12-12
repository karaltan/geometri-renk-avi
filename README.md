# Geometri ve Renk Avı (İlkokul 1. Sınıf)

İlkokul 1. sınıf öğrencileri için **şekilleri**, **renkleri** ve **renkli şekilleri** süreye karşı bulma oyunu.

## Paket İçeriği
- `index.html`: Tek dosyalık, sesli okumalı ve çevrimdışı uyumlu oyun arayüzü.
- `manifest.json` & `sw.js`: PWA ve çevrimdışı çalışma dosyaları.
- `icons/icon-192.png` & `icons/icon-512.png` (ve kök dizinde `icon-512.png`): 512x512 özel uygulama ikonu.
- `.github/workflows/build-apk.yml`: GitHub Actions üzerinden otomatik Android APK derleyici.
- `.nojekyll`: GitHub Pages uyumluluk dosyası.

## GitHub Pages Üzerinde Yayınlama
1. GitHub'da yeni bir depo (ör. `geometri-renk-avi`) oluşturun ve ZIP içindeki tüm dosya ve klasörleri (`.github` dahil) depoya yükleyin.
2. **Settings > Pages** bölümüne girin.
3. **Source** kısmından `Deploy from a branch` seçip `main` dalını (`/(root)`) kaydedin.
4. Birkaç dakika içinde oyununuz `https://<kullanici-adiniz>.github.io/geometri-renk-avi/` adresinde yayına girecektir.

## Otomatik Android APK Üretme
1. Dosyaları GitHub deposuna gönderdiğinizde **Actions** sekmesinde `Build Android APK` iş akışı otomatik olarak çalışır.
2. İşlem tamamlandığında (yaklaşık 3-4 dakika) ilgili workflow sayfasının en altındaki **Artifacts** bölümünden `Geometri-ve-Renk-Avi-APK` dosyasını indirip Android cihazınıza kurabilirsiniz.
3. İsterseniz **WebIntoApp** üzerinden paketlemek için doğrudan `index.html` ve `icon-512.png` dosyalarını da kullanabilirsiniz.
