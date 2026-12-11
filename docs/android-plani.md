# Android / Google Play — Yol Planı

Durum (12 Aralık 2026): iOS 1.0 App Store incelemesinde. Android için kod tarafı büyük ölçüde
hazır; eksikler hesap, Firebase kimliği, test cihazı ve Google'ın zorunlu test süresi.

**Toplam süre tahmini: ~3 hafta.** Bunun ~2 haftası Google'ın "kapalı test" bekleme şartı;
bizim iş yükümüz 1–2 gün.

---

## Hazır olanlar (dokunmaya gerek yok)

- `app.json` → `android.package: com.poyrazmobilya.app`, adaptive icon.
- Bildirim ikonu `assets/notification-icon.png`: 96×96, beyaz siluet, şeffaf zemin (Android
  kuralına uygun).
- `lib/notifications.ts`: Android bildirim kanalı (`default`, HIGH) kuruluyor; soğuk açılış
  yönlendirme düzeltmesi (`218fe2f`) Android için de geçerli.
- Push backend (Sanity webhook → `/api/push` → Expo Push API) platformdan bağımsız; Android
  token'ları da aynı `pushToken` listesine düşer, ek iş yok.
- Expo SDK 57 → targetSdk Google Play'in güncel şartını karşılıyor.
- Mağaza metinleri iOS'tan uyarlanacak (`docs/app-store/magaza-bilgileri.md`).

---

## Adım 0 — Kararlar ve ön koşullar (yarın ilk iş)

1. **Test cihazı.** Kullanıcının Android telefonu yok. Seçenekler:
   - **(Önerilen)** Ödünç bir Android telefon (işletme sahibi, Tarık, bir çalışan). Gerçek push
     testi için şart: emülatörde `Device.isDevice` false döner ve token alınmaz.
   - Android Studio emülatörü (bu Mac'te kurulu değil): arayüz testleri için yeterli, push için
     değil.
2. **Google Play geliştirici hesabı kimin adına?** Şahıs şirketi → **kişisel (personal)** hesap,
   **işletme sahibinin Google hesabıyla**, 25 $ tek seferlik. Kimlik doğrulaması (nüfus
   cüzdanı/ehliyet) ve telefon doğrulaması istenir; onay birkaç gün sürebilir.
   → **Bugün/yarın başlatılmalı**, çünkü diğer her şey buna bağlı.
3. **Kapalı test için testçi listesi.** Yeni kişisel hesaplarda üretime çıkmadan önce kapalı
   testte **en az 12 testçinin 14 gün kesintisiz** katılması gerekiyor (sayıyı Play Console'da
   teyit et; Google bu eşiği daha önce değiştirdi). Testçiler: bayiler, çalışanlar, aile.
   Gmail adreslerini bir Google Grubu'nda veya e-posta listesinde toplamak işi kolaylaştırır.
   → **Müşteriden şimdiden liste istenmeli.**

## Adım 1 — Firebase (FCM teslim kanalı) · ~30 dk

Firebase yalnızca Android'in bildirim teslim kanalı; içerik/veri tutmaz, ücretsiz.
Ayrıntı: `mobile/README.md` §4.

1. Firebase Console → yeni proje (`poyraz-mobil`, Analytics **kapalı**) — işletme sahibinin veya
   şirket Gmail'inin hesabıyla.
2. Android uygulaması ekle: paket `com.poyrazmobilya.app`.
3. `google-services.json` → `mobile/` köküne, `app.json`'a
   `"googleServicesFile": "./google-services.json"`. **Commit edilir** (gizli değil).
4. Proje ayarları → Hizmet hesapları → yeni özel anahtar (JSON). **Repoya girmez.**
5. `eas credentials -p android` → FCM V1 → 4. adımdaki dosyayı yükle; sonra yerel kopyayı sil.

## Adım 2 — Test build'i ve push testi · ~1 saat (+ build süresi)

1. `eas build -p android --profile preview` → APK (internal dağıtım, cihaz kaydı gerekmez).
2. Ödünç telefona APK'yı kur (link/QR), izin ver → Studio "Kayıtlı Cihazlar"da `platform: android`
   kaydı görünmeli.
3. Ürüne bağlı test duyurusu → bildirim gelir, dokununca ürün açılır; uygulama kapalıyken de dene.
4. Android'e özgü kontroller: geri tuşu (story izleyici, tam ekran galeri modalı), bildirim
   ikonu/renk, karanlık mod, WhatsApp/telefon intent'leri, klavye bayilik formunu örtüyor mu.

## Adım 3 — Play Console'da uygulama · ~2 saat

Hesap onaylanınca:

1. **Uygulama oluştur:** ad "Poyraz Mobilya", dil Türkçe, uygulama (oyun değil), ücretsiz.
2. **Mağaza girişi:**
   - Kısa açıklama (80 karakter) — yeni yazılacak.
   - Tam açıklama (4000) — iOS açıklaması.
   - Uygulama ikonu 512×512, **öne çıkan grafik 1024×500** (yeni hazırlanacak),
     telefon ekran görüntüleri (en az 2; iOS görüntüleri değil, Android'den alınmalı).
3. **Uygulama içeriği beyanları:** gizlilik politikası URL'si; reklam yok; uygulama erişimi
   (giriş yok); içerik derecelendirmesi (IARC anketi — iOS'taki gibi hepsi "hayır");
   hedef kitle (18+ / genel, çocuklara yönelik değil); **Veri güvenliği formu** — iOS App
   Privacy eşlemesi:
   | Play kategorisi | Veri | Amaç | Paylaşım |
   | --- | --- | --- | --- |
   | Kişisel bilgiler | Ad, e-posta, telefon, adres (şehir/ilçe), diğer (firma) | Uygulama işlevi | Yok |
   | Mesajlar / diğer içerik | Bayilik mesajı (isteğe bağlı) | Uygulama işlevi | Yok |
   | Cihaz veya diğer kimlikler | Push token | Uygulama işlevi | Yok |
   Aktarımda şifreli: evet (HTTPS). Silme talebi: e-posta ile (info@poyrazmobilya.com).
4. **Ülkeler:** iOS'la tutarlı olarak yalnızca Türkiye.

## Adım 4 — Production build ve kapalı test · ~1 saat, sonra 14 gün bekleme

1. `eas build -p android --profile production` → AAB.
2. **İlk AAB Play Console'a elle yüklenir** (Google API ile ilk yüklemeye izin vermiyor) →
   Kapalı test kanalı → testçi listesi → yayınla.
3. Sonraki sürümler için: Google Cloud'da Play API servis hesabı (Firebase'dekinden ayrı) →
   `eas.json` `submit.production.android.serviceAccountKeyPath` → `eas submit -p android`.
   Anahtar dosyası repoya girmez.
4. Testçiler katılım linkinden kabul eder ve uygulamayı kurar; **14 gün boyunca ≥12 aktif testçi**.

## Adım 5 — Üretime erişim ve yayın

1. 14 gün dolunca Play Console → "Üretime erişim başvurusu" (test süreci hakkında kısa anket).
2. Onay (genelde birkaç gün) → Üretim kanalına aynı AAB'yi yükselt → inceleme → yayın.

---

## Müşteriden istenecekler (yarın iletilecek liste)

- [ ] İşletme sahibinin Google hesabıyla Play geliştirici kaydı + 25 $ + kimlik doğrulama
- [ ] Test için ödünç bir Android telefon
- [ ] En az 12–15 testçinin Gmail adresi (kapalı test, 14 gün)
- [ ] Öne çıkan grafik için tercih (logo + ürün görseli; biz hazırlayabiliriz)

## Riskler

- **Kapalı test şartı** en uzun kalem; testçi listesi geç gelirse süre uzar.
- Kişisel hesapta Play, geliştirici adını (işletme sahibinin adı) mağazada gösterir — iOS'taki
  satıcı satırıyla aynı durum.
- `Device.isDevice` kontrolü emülatörde token'ı bilerek engelliyor; push testi gerçek cihaz ister.
