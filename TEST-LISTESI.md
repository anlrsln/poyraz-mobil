# Bekleyen Testler

`feat/push-bildirim` main'e merge edildi (PR #1, `0291c21`). Aşağıdakiler sırayla
yapılacak; her adım bir öncekine bağlı.

Son kontrol: 14 Kasım 2026 — A1–A3 geçti. `feat/story` da merge edildi (PR #2, `880f160`).

---

## A. Canlı ortam hazırlığı

- [x] **A1. Vercel deploy.** _(14 Kasım: route'lar canlıda yanıt veriyor)_ Vercel panelinde `main` için son deploy'un `0291c21`
      commit'ini içerdiğini ve "Ready" olduğunu doğrula.
- [x] **A2. Route'lar canlıda.** _(14 Kasım: `/api/push` → 401, `/api/push-token` → 400 "Geçersiz token.")_ İkisi de 404 değil, aşağıdaki kodları dönmeli:
  ```bash
  # secret yok → 401
  curl -s -o /dev/null -w "%{http_code}\n" -X POST https://www.poyrazmobilya.com/api/push \
    -H 'content-type: application/json' -d '{}'
  # geçersiz token → 400 (hiçbir şey yazmaz)
  curl -s -w "\n%{http_code}\n" -X POST https://www.poyrazmobilya.com/api/push-token \
    -H 'content-type: application/json' -d '{"token":"gecersiz"}'
  ```
- [x] **A3. Studio menüsü.** Canlı Studio'da sol menüde "Duyurular (Push Bildirim)",
      "Story'ler (Mobil Uygulama)" ve "Kayıtlı Cihazlar" görünüyor.
      _(14 Kasım: üçü de canlı Studio bundle'ında var; giriş yapıp gözle de bakılmalı)_
- [x] **A4. Sanity webhook.** _(3 Aralık: "Push Bildirim" adıyla oluşturuldu; ücretsiz plandaki 2 webhook hakkının ikincisi)_ Manage → API → Webhooks → Create:

  | Alan | Değer |
  | --- | --- |
  | URL | `https://www.poyrazmobilya.com/api/push` |
  | Dataset | `production` |
  | Trigger | Create, Update |
  | Filter | `_type == "duyuru" && !defined(sentAt) && sendPush == true` |
  | Projection | `{ _id }` |
  | HTTP method | POST |
  | Header | `x-webhook-secret: <SANITY_WEBHOOK_SECRET>` (Vercel'deki değerle aynı) |

- [x] **A5. Webhook bağlantısı.** _(3 Aralık: cihaz kayıtlıyken yapıldı; teslim kaydı 200, `sent: 1`, Expo `status: ok`)_ Cihaz kayıtlı değilken `sendPush` açık bir test duyurusu
      yayınla. Webhook teslim kaydında yanıt `200` ve `skipped` olmalı (401 ise secret
      uyuşmuyor). Test duyurusunu sonra sil.

## B. Gerçek cihaz (development build gerekir, Expo Go yetmez)

Önkoşul: Android için Firebase `google-services.json` + FCM anahtarı
(`mobile/README.md`), iOS için ücretli Apple Developer hesabı.

- [x] **B1.** _(3 Aralık: kullanıcı "hepsi okey gibi" dedi; TestFlight build'inde tekrar bakılacak)_ Uygulama açılır, splash 2,3 sn görünür, izin ekranı gelir.
- [x] **B2.** _(3 Aralık: iPhone preview build; ilk açılıştaki izin ekranından kayıt düşmedi, Daha Fazla → Bildirimler satırına uzun basarak yeniden denenince kaydoldu — ilk açılış yolu temiz kurulumda tekrar denenmeli)_ "Bildirimlere İzin Ver" → izin verilir, Studio'da "Kayıtlı Cihazlar" altında
      cihaz görünür.
- [x] **B3.** _(3 Aralık: kullanıcı "hepsi okey gibi" dedi; TestFlight build'inde tekrar bakılacak)_ Ürün detayında WhatsApp butonu doğru numarayla, ürün adını içeren mesajla açılır.
- [x] **B4.** _(3 Aralık: kullanıcı "hepsi okey gibi" dedi; TestFlight build'inde tekrar bakılacak)_ Bayilik formu gönderilir, Studio'da "Bayilik Başvuruları"nda kayıt oluşur.
- [x] **B5.** _(3 Aralık: bildirim iPhone'a düştü, dokununca doğru ürün açıldı. 11 Aralık TestFlight 1.0.0 (4): uygulama kapalıyken bildirime dokununca logoda kalıyordu → `218fe2f` ile düzeltildi, 1.0.0 (5)'te iki telefonda geçti)_ Studio'da `product` referanslı bir duyuru yayınla → telefona bildirim düşer →
      dokununca **doğru ürün ekranı** açılır.
- [x] **B6.** _(3 Aralık: tekrar yayında bildirim gitmedi)_ Aynı duyuruyu tekrar yayınla → ikinci bildirim gitmez (`sentAt` dolu).
- [x] **B7.** _(3 Aralık: kullanıcı "hepsi okey gibi" dedi; TestFlight build'inde tekrar bakılacak)_ Uçak modunda açılış: hata ekranı çıkar, bağlantı gelince "Tekrar dene" çalışır.

## C. Story (simülatör yeterli)

- [x] **C1.** Studio'da story yayınla → ana sayfada yuvarlak çıkar. _(13 Kasım, yerel Studio)_
- [x] **C2.** _(3 Aralık: kullanıcı "hepsi okey gibi" dedi; TestFlight build'inde tekrar bakılacak)_ Dokun → kareler sırayla oynar; ileri/geri, basılı tut duraklat, aşağı kaydır kapat.
- [x] **C3.** _(3 Aralık: kullanıcı "hepsi okey gibi" dedi; TestFlight build'inde tekrar bakılacak)_ Ürün seçili story'de ürünün görselleri kare olarak eklenir; "Ürünü İncele" doğru ürünü açar.
- [x] **C4.** _(3 Aralık: kullanıcı "hepsi okey gibi" dedi; TestFlight build'inde tekrar bakılacak)_ Kapat → halka gri, yuvarlak sona kayar; uygulama kapatılıp açılınca gri kalır.
- [x] **C5.** _(3 Aralık: kullanıcı "hepsi okey gibi" dedi; TestFlight build'inde tekrar bakılacak)_ `publishedAt` 8 gün önceye çekilince kaybolur, yarına çekilince görünmez.
- [x] **C6.** _(3 Aralık: kullanıcı "hepsi okey gibi" dedi; TestFlight build'inde tekrar bakılacak)_ Video kare oynar (önce `eas build -p ios --profile development-simulator` gerekir).
- [x] **C7.** _(3 Aralık: kullanıcı "hepsi okey gibi" dedi; TestFlight build'inde tekrar bakılacak)_ Karanlık modda halka ve başlık renkleri doğru.

## Daha önce geçenler (tekrar gerekmez)

Simülatör + yerel Next dev sunucusu, 13 Eylül: ana sayfa gerçek Sanity verisiyle,
koleksiyon → ürün → tam ekran zoom, karanlık modun hatırlanması, uygulama içi bildirim
merkezi, `/api/push` hata kodları ve mükerrer gönderim koruması, `/api/push-token` kaydı.
