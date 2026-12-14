# DersPlan
Next.js ve React ile hazırlanmış haftalık özel ders takip uygulaması. Öğrenciler, ders türleri ve 60 dakikalık randevular yönetilir. Veriler tarayıcı LocalStorage alanında tutulur.

## Kurulum
Node.js 20.9 veya üzeri gerekir.

```bash
npm install
npm run dev
```
http://localhost:3000 adresini açın.

## Kullanım
Öğrenciler ve Ders türleri sekmelerinden kayıt ekleyin. Ayarlar bölümünden çalışma saatlerini belirleyin. Takvimde boş bir hücreye tıklayarak ders oluşturun. Mevcut derse tıklayarak düzenleyin veya silin. Aynı saat için ikinci ders kaydedilemez. Saatler tam saat olarak seçilir ve tüm günlere uygulanır.

## Teknolojiler
Next.js App Router, React, JavaScript, saf CSS, LocalStorage.

## Yapay zeka kullanımı
ChatGPT ile özellik planlama, veri modeli, React bileşenleri, CSS, çakışma kontrolü ve README taslağı oluşturuldu. Kodun çalıştırılarak doğrulanması ve kullanıcı kabul testleri teslim öncesinde yapılmalıdır.

## Yayınlama
`npm run build` komutu Next.js üretim derlemesini `.next` klasöründe oluşturur. Vercel'de GitHub deposunu içe aktarın. Framework Preset: Next.js; Root Directory: package.json dosyasının bulunduğu dizin; Output Directory: varsayılan (Override kapalı). Değişiklikleri kaydedip yeniden deploy edin. Yerel üretim testi için `npm run build` ardından `npm start` çalıştırın.

## Teslim kontrolü
- Uygulamayı yerelde çalıştırın; kayıt, düzenleme, silme, çakışma ve sayfa yenileme testlerini yapın.
- Gerçek uygulamadan ekran görüntüsü alıp README dosyasına ekleyin.
- GitHub üzerinde public depo oluşturun ve kaynak kodu yükleyin.
- Canlı yayın ve GitHub bağlantılarını teslim formuna ekleyin.

## Sınırlamalar
Sunucu, kullanıcı hesabı veya cihazlar arası senkronizasyon yoktur. Tarayıcı verileri silinirse kayıtlar kaybolur.
