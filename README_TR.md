# MERKEZ İLETİŞİM – başlangıç projesi

Bu paket, Android ve iPhone'da tarayıcıdan çalışabilen, ana ekrana kurulabilen responsive PWA başlangıç uygulamasıdır. Aynı kaynak kod web sitesi olarak da yayınlanabilir.

## Şu anda çalışan arayüz
- Mobil uyumlu ana sayfa ve hizmet kataloğu
- Hizmet arama
- Teknik servis talep formu
- 2. el ilan başvuru formu
- Haberleri Supabase'den okuma
- Supabase e-posta/şifre oturum açma arayüzü
- Mağaza, reklam, fatura, oyun, eczane ve hava durumu modül ekranları için başlangıç alanları

## Önemli: Henüz canlı hizmet olmayan bölümler
Fatura ödeme, oyun bakiyesi, banka/kart tahsilatı, gerçek zamanlı hava durumu, nöbetçi eczane ve haber akışı için ilgili sağlayıcıların API/iş ortaklığı ve sunucu tarafı entegrasyonları gerekir. Bu paket bunları varmış gibi göstermez. Gerçek ödeme almaya başlamadan önce lisanslı/ yetkili ödeme kuruluşu ile anlaşın. Kart bilgisi uygulamada tutulmamalıdır.

## 1) Supabase çevrimiçi veritabanı
1. Android telefonunuzda Chrome ile https://supabase.com adresini açın.
2. Hesap oluşturup New project seçin.
3. Proje adı olarak `merkez-iletisim` yazın; güçlü bir veritabanı parolası belirleyin.
4. Project Settings > API bölümünden Project URL ve anon/public key değerlerini alın.
5. Sol menüden SQL Editor > New query açın.
6. `supabase/schema.sql` dosyasının tamamını yapıştırıp Run'a basın.
7. Authentication > Users bölümünden yönetici kullanıcı oluşturun. Kayıt yönteminde e-posta doğrulamasını açık tutun.
8. Proje ana dizinindeki `.env.example` dosyasını `.env` olarak kopyalayın ve URL ile anon key değerlerini yazın. `service_role` anahtarını ASLA uygulamaya koymayın.

## 2) İnternete yayınlama (Android telefondan)
Bu proje Vite tabanlı web/PWA uygulamasıdır. En kolay yol GitHub + Netlify:
1. https://github.com üzerinde hesap açın.
2. New repository ile `merkez-iletisim` adlı özel bir depo oluşturun.
3. ZIP içeriğini çıkarıp tüm dosyaları depoya yükleyin. `.env` dosyasını GitHub'a yüklemeyin.
4. https://app.netlify.com adresinde GitHub ile oturum açın ve Add new site > Import an existing project seçin.
5. GitHub deposunu seçin.
6. Build command: `npm run build`; Publish directory: `dist`.
7. Site configuration / Environment variables bölümüne `VITE_SUPABASE_URL` ve `VITE_SUPABASE_ANON_KEY` ekleyin.
8. Deploy site seçin. Netlify size `https://....netlify.app` biçiminde çevrimiçi adres verir.
9. Supabase Authentication > URL Configuration içinde Site URL alanına bu adresi yazın.

## 3) Telefona uygulama gibi kurma
- Android: Netlify adresini Chrome'da açın > üç nokta > Ana ekrana ekle / Uygulamayı yükle.
- iPhone: Safari'de adresi açın > Paylaş > Ana Ekrana Ekle.
Bu yöntem mağaza dışı PWA kurulumu sağlar. Google Play / App Store'da yayınlamak için ayrıca mağaza geliştirici hesapları ve paketleme/yayınlama adımları gerekir.

## 4) Yerel bilgisayarda geliştirme
Node.js 20+ kurulu bilgisayarda:
```bash
npm install
cp .env.example .env
npm run dev
```
Derleme:
```bash
npm run build
```

## 5) Güvenlik ve canlıya geçiş öncesi
- Yönetici rolü ve tablo bazlı yetkilendirme ayrıca tamamlanmalı.
- İlanlar ve mağazalar yayınlanmadan önce yönetici onayından geçmeli.
- Dosya/fotoğraf yükleme için Supabase Storage bucket ve erişim kuralları eklenmeli.
- Fatura ve oyun yüklemeleri için yetkili sağlayıcı sözleşmeleri/API'leri bağlanmalı.
- Ödeme işlemleri yalnızca sağlayıcının güvenli ödeme sayfası/SDK'sı üzerinden yapılmalı.
- Gizlilik politikası, KVKK aydınlatma metni, kullanım koşulları ve mesafeli satış/iade metinleri hazırlanmalı.
- Eczane ve hava durumu verileri güvenilir ve güncel kaynaklardan alınmalı.
- Haberler için telif ve kaynak gösterimi kurallarına uyulmalı.

## Teknik not
Bu paket çalışan bir ön yüz prototipi ve Supabase'e bağlanabilen başlangıç altyapısıdır; tamamlanmış ticari ödeme sistemi veya mağazalara yüklenmeye hazır yerel APK/IPA değildir.
