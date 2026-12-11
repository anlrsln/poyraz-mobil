# App Store — Mağaza Bilgileri (Poyraz Mobilya 1.0)

> **12 Aralık 2026: 1.0 (build 5) bu değerlerle incelemeye gönderildi.** Farklar: birincil dil
> Türkçe (EAS'in açtığı boş English (U.S.) kaydı silindi — ad çakışması yüzünden ikisi birlikte
> tutulamıyor); yalnızca Türkiye; yayın "elle". Ekran görüntüleri: Apple zorunlu boyutu artık
> 6,1"/6,3" (1206×2622) — `shots/final-6.3/`; 1320×2868 asılları `shots/final/`.

App Store Connect → Apps → Poyraz Mobilya. Aşağıdaki alanlar sırayla doldurulur.
Karakter sınırları parantez içinde; metinler sınırların altında.

---

## 1. App Information (sol menü → General → App Information)

| Alan | Değer |
| --- | --- |
| Name (30) | `Poyraz Mobilya` |
| Subtitle (30) | `Toptan Mobilya Kataloğu` |
| Primary Category | **Shopping** (Alışveriş) |
| Secondary Category | **Lifestyle** (Yaşam Tarzı) |
| Content Rights | "Does not contain, show, or access third-party content" |
| Age Rating | Aşağıdaki §4 |

## 2. Pricing and Availability

- Price: **Free** (Ücretsiz)
- Availability: **Yalnızca Türkiye** önerilir. Uygulama tamamen Türkçe; AB ülkeleri seçilmezse
  "EU trader status" (DSA) beyanı gerekmez. İleride başka ülke eklenebilir.

## 3. App Privacy (sol menü → General → App Privacy)

Privacy Policy URL: `https://www.poyrazmobilya.com/gizlilik-sozlesmesi`

"Do you or your third-party partners collect data from this app?" → **Yes**

| Veri türü (Apple adı) | Nereden | Purpose | Linked to user | Tracking |
| --- | --- | --- | --- | --- |
| Contact Info → **Name** | Bayilik formu (ad, soyad) | App Functionality | Yes | No |
| Contact Info → **Email Address** | Bayilik formu | App Functionality | Yes | No |
| Contact Info → **Phone Number** | Bayilik formu | App Functionality | Yes | No |
| Contact Info → **Other User Contact Info** | Bayilik formu (firma, şehir, ilçe) | App Functionality | Yes | No |
| User Content → **Other User Content** | Bayilik formu (mesaj, isteğe bağlı) | App Functionality | Yes | No |
| Identifiers → **Device ID** | Push bildirim token'ı | App Functionality | No | No |

Toplanmayanlar: konum, kullanım/analitik, çökme raporu, reklam kimliği, satın alma, sağlık,
kişiler, fotoğraf. Uygulamada analitik veya reklam SDK'sı yok; takip (tracking) yok.

> Öneri (engel değil): sitedeki gizlilik sözleşmesinde mobil uygulamadan ve bildirim için
> saklanan cihaz token'ından bir cümleyle bahsedilmesi KVKK açısından iyi olur.

## 4. Age Rating (yaş derecelendirmesi)

Tüm sorulara **None / No**. Sonuç: **4+**.
(Şiddet, cinsellik, kumar, alkol vb. yok; kullanıcı içeriği, sohbet, reklam, konum paylaşımı,
tanışma, sınırsız web erişimi yok — dış bağlantılar Safari/WhatsApp'ta açılır.)

---

## 5. Sürüm sayfası (Distribution → iOS App → 1.0 Prepare for Submission)

### Promotional Text (170)

```
Yeni koleksiyonlar, kampanyalar ve fuar duyuruları anında telefonunuzda. Poyraz Mobilya'nın tüm ürün kataloğu artık cebinizde.
```

### Description (4000)

```
1972'den bu yana Kayseri'de üretim yapan Poyraz Mobilya'nın toptan ürün kataloğu artık uygulamada.

Yatak odası, yemek odası, oturma grubu, TV ünitesi ve tekil ürünlerden oluşan 160'tan fazla modeli koleksiyon koleksiyon inceleyin; ürün görsellerini tam ekranda yakınlaştırarak detaylarına bakın.

BİLDİRİMLERLE İLK SİZ HABERDAR OLUN
• Koleksiyona eklenen yeni ürünler
• Bayilere özel kampanya ve duyurular
• Tükenmek üzere olan modeller
• Fuar ve etkinlik tarihleri
Bildirime dokunduğunuzda doğrudan ilgili ürün açılır.

UYGULAMADA NELER VAR
• Koleksiyonlar ve ürün detayları, tam ekran görsel galerisi
• Ürün araması
• Ana sayfada yeni ürün ve kampanya hikâyeleri
• Tek dokunuşla WhatsApp'tan ürün hakkında bilgi alma veya arama
• Bayilik başvurusu
• Kurumsal bilgiler, bayi galerisi ve videolar
• Açık ve karanlık tema

Kayseri Organize Sanayi Bölgesi'ndeki 4.000 m² üretim tesisimiz ve 1.000 m² showroomumuzla Türkiye'nin dört bir yanındaki bayilerimize hizmet veriyoruz. Bayimiz olmak için uygulamadaki başvuru formunu doldurabilirsiniz.
```

### Keywords (100) — virgülle, boşluksuz

```
mobilya,toptan,bayi,kayseri,yatak odası,yemek odası,oturma grubu,tv ünitesi,katalog,koltuk
```

### URL'ler

| Alan | Değer |
| --- | --- |
| Support URL | `https://www.poyrazmobilya.com/iletisim` |
| Marketing URL | `https://www.poyrazmobilya.com` |
| Copyright | `2026 Poyraz Mobilya` |

### Build

**Build** bölümünde **+** → **1.0.0 (5)** seç. (Şifreleme sorusu `app.json` ayarıyla otomatik
geçer.)

### App Review Information

- **Sign-In required:** kapalı (uygulamada üyelik yok)
- **Contact:** sahibin adı, telefonu, e-postası (Apple inceleme sırasında soru sorarsa buraya ulaşır)
- **Notes** (İngilizce — inceleme ekibi için):

```
Poyraz Mobilya is a furniture manufacturer (est. 1972, Kayseri, Turkey) selling wholesale to dealers. This app is the native catalog for its dealers and customers.

Native features:
- Push notifications: the company publishes announcements (new products, campaigns, trade fairs) from its CMS; tapping a notification opens the related product screen.
- Home-screen stories (images/videos) published from the CMS, visible for 7 days.
- Full-screen product galleries with pinch-to-zoom, collection browsing and product search.
- Dealer application form (submitted to the company's backend).
- WhatsApp / phone contact buttons prefilled with the product name.
- Light/dark theme.

No account or login is required. There are no in-app purchases and prices are not shown (wholesale pricing is handled directly with dealers).
```

### Version Release

**Manually release this version** önerilir: Apple onayından sonra yayına alma zamanını siz seçersiniz.

---

## 6. Ekran görüntüleri

- Gerekli: **6,9" iPhone** — 1320 × 2868 (1290 × 2796 de kabul), en az 3, en fazla 10, PNG/JPG.
- iPad gerekmez (`supportsTablet: false`).
- Önerilen sıra:
  1. Ana sayfa (story'ler + öne çıkan ürünler)
  2. Koleksiyonlar
  3. Ürün detayı (galeri)
  4. Bildirim merkezi
  5. İletişim veya bayilik formu
  6. Karanlık modda ana sayfa (isteğe bağlı)
