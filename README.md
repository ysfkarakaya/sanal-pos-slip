# Sanal POS slibi

Ödeme onaylanınca slibi, fiziksel POS cihazındaki gibi sesiyle birlikte kartın üstünden basan 3 boyutlu ödeme ekranı.

<a href="docs/tanitim.mp4"><img src="docs/onizleme.gif" width="240" alt="Kart bilgileri giriliyor, ödeme onaylanıyor ve slip kartın üstünden çıkıyor"></a>

**[▶ Sesli videoyu izle](docs/tanitim.mp4)** (22 saniye, MP4). Önizlemeye tıklayınca da açılır.

> **Bu bir arayüz çalışmasıdır.** Gerçek ödeme almaz, hiçbir yere veri göndermez. Gerçek kart bilgisi girmeyin. Marka, mağaza ve slip bilgileri örnektir.

## Neler var

- Yazdıkça rakamları kabartma olarak basılan 3D metal kart; güvenlik kodunda arkasını döner, sürükleyerek çevrilir
- Tek çekim, 3 ve 6 taksit seçenekleri
- Banka onayı beklerken ışıldayan nar taneleri ve onayda çizilen tik madalyonu
- Satır satır basılan, kıvrılan ve çekerek koparılan slip
- Tuş, okutma, onay, yazıcı ve koparma sesleri (ses dosyası yok, tarayıcıda üretilir)
- Kart numarası, tarih ve güvenlik kodu kontrolleri, reddedilen kart akışı
- Mobil ve masaüstü düzeni, hareket azaltma tercihi desteği, WebGL yoksa düz görünüm

## Çalıştırma

Kurulum veya derleme yok. `index.html` dosyasını tarayıcıda açmanız yeterli. Three.js ve yazı tipleri CDN'den yüklendiği için internet bağlantısı gerekir.

İsterseniz yerel sunucuyla da açabilirsiniz:

```bash
python3 -m http.server 8000
```

Ardından `http://localhost:8000` adresine gidin.

## Test kartları

| Sonuç | Kart numarası | Tarih | Kod |
| --- | --- | --- | --- |
| Onaylanır | 4242 4242 4242 4242 | 09/29 | 318 |
| Reddedilir | 4000 0000 0000 0002 | 04/28 | 204 |

Sonuç tarayıcıda taklit edilir. Reddedilen numara dışındaki geçerli numaralar onaylanır.

## Kendinize uyarlama

Her şey `index.html` içindedir:

| Ne | Nerede |
| --- | --- |
| Mağaza, ürünler, tutar, taksitler | `SHOP`, `ITEMS`, `TK` |
| Renkler | `:root` CSS değişkenleri |
| Slip içeriği | `drawSlip()` |
| Kart tasarımı | `cFront` dokusu ve `drawInk()` |
| Sesler ve seviyeleri | `fx` ve `VOL` |
| Ödeme akışı | `form` öğesinin `onsubmit` işleyicisi |

## Canlıda kullanmadan önce

Kart verisini kendi sunucunuzdan geçirmeyin. Formu, ödeme sağlayıcınızın güvenli alanları veya ortak ödeme sayfasıyla değiştirin, onay sonucunu sunucu tarafında doğrulayın. Animasyonu yalnızca doğrulanmış sonuçtan sonra başlatın.

## Kullanılanlar

[Three.js](https://threejs.org) r160, Web Audio API, Canvas 2D. Çerçeve ve derleme aracı yok.
