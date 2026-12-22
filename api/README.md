# BPR 103 Ödev 2 – Kafe Sipariş Sistemi

- Ders Kodu: BPR 103
- Ders Adı: Web Tasarımı ve Kodlama
- Dönem: 2026-2027 Güz
- Öğretim Elemanı: Öğr. Gör. Hüseyin Umut Yüksel
- Ödev No: 2
- Ödev Adı: Kafe Sipariş Sistemi
- Öğrenci Adı Soyadı: Yağmur Kaya
- Öğrenci No: 260053027
- Program: Bilgisayar Programcılığı
- GitHub Kullanıcı Adı: Yok
- GitHub Repo Linki: Yok
- Yayın Adresi (Ön Yüz): Yok
- API Adresi: Yok

## Dalga Kafe API

Alanya'daki sahil kafesi Dalga Kafe'nin ürünlerini ve siparişlerini JSON dosyalarında saklayan Node.js + Express REST API'si. Ürünler `urunler.json`, siparişler `siparisler.json` dosyasında durur.

| Dosya | Görevi |
| --- | --- |
| `server.js` | Yollar, CORS ayarı, 404 ve hata yakalayıcı |
| `depo.js` | `readFile` / `writeFile` ile `urunleriOku`, `urunleriYaz`, `siparisleriOku`, `siparisleriYaz` |
| `denetim.js` | `KATEGORILER`, `urunDenetle`, `siparisDenetle` |
| `urunler.json` | 20 ürün (4 kategori, her kategoride 5 ürün, 2'si stokta yok) |
| `siparisler.json` | Siparişler (başlangıçta boş dizi) |

## Kendi bilgisayarında çalıştırma

Bu komutları deponun kök klasöründe çalıştırın:

```bash
npm install
npm run dev
```

Sunucu `http://localhost:3000` adresinde açılır (`process.env.PORT` varsa o port kullanılır). `npm start` dosya değişikliklerini izlemeden çalıştırır; Render bu komutu kullanır.

CORS yalnızca iki kökene izin verir: GitHub Pages adresi (`https://kullaniciadi.github.io`) ve Vite geliştirme sunucusu (`http://localhost:5173`). Bu adresler `server.js` içindeki `IZINLI_KOKENLER` dizisindedir.

## Yollar

Hatalı isteklerin cevabı her zaman `{ "hata": "...", "ayrintilar": ["..."] }` biçimindedir. `ayrintilar` yalnızca `POST` ve `PUT` gövdesinin denetim hatalarında bulunur.

| Yöntem | Yol | Sorgu parametreleri / gövde | Başarılı | Hatalı |
| --- | --- | --- | --- | --- |
| GET | `/` | – | 200 | – |
| GET | `/api/urunler` | `kategori`, `ara`, `vejetaryen=true`, `stokta=true`, `enFazlaFiyat`, `sirala=fiyat-artan\|fiyat-azalan` | 200 | 400 |
| GET | `/api/urunler/istatistik` | – | 200 | – |
| GET | `/api/urunler/:id` | – | 200 | 400, 404 |
| POST | `/api/urunler` | `{ ad, kategori, fiyat, aciklama, vejetaryen, stokta }` | 201 | 400 |
| PUT | `/api/urunler/:id` | `{ ad, kategori, fiyat, aciklama, vejetaryen, stokta }` (hepsi) | 200 | 400, 404 |
| DELETE | `/api/urunler/:id` | – | 204 | 400, 404 |
| GET | `/api/siparisler` | `durum=hazirlaniyor\|hazir\|teslim-edildi` | 200 | 400 |
| GET | `/api/siparisler/:id` | – | 200 | 400, 404 |
| POST | `/api/siparisler` | `{ masaNo, kalemler: [{ urunId, adet }] }` | 201 | 400 |
| PUT | `/api/siparisler/:id` | `{ durum }` (yalnızca bir sonraki durum) | 200 | 400, 404 |
| DELETE | `/api/siparisler/:id` | – (yalnızca `hazirlaniyor` durumunda) | 204 | 400, 404 |
| * | Tanımlanmamış adresler | – | – | 404 |

Kategoriler: `kahve`, `soguk-icecek`, `tatli`, `atistirmalik`.

`enFazlaFiyat` ön yüzde kullanılmaz; tarayıcının adres çubuğundan denenebilir:

- `/api/urunler?enFazlaFiyat=100` → fiyatı 100 TL'yi geçmeyen ürünler
- `/api/urunler?kategori=tatli&enFazlaFiyat=100&sirala=fiyat-artan` → 100 TL ve altındaki tatlılar, ucuzdan pahalıya
- `/api/urunler?enFazlaFiyat=abc` ya da `/api/urunler?enFazlaFiyat=` → 400

## Örnek `fetch` kodları

Aşağıdaki kodlar API adresi açıkken o sekmenin tarayıcı konsolunda çalıştırılır (başka bir sitenin sekmesinde CORS hatası alınır). `API` değişkenini kendi adresinizle değiştirin.

```js
const API = "https://bpr103-odev2-api-260053027.onrender.com";
const goster = async (cevap) => console.log(cevap.status, cevap.status === 204 ? "(gövdesiz)" : await cevap.json());
```

### GET /

```js
fetch(API + "/").then(goster);
```

![GET /](ekran-goruntuleri/01-kok.png)

### GET /api/urunler (filtreli)

```js
fetch(API + "/api/urunler?kategori=tatli&stokta=true&sirala=fiyat-artan").then(goster);
```

![GET /api/urunler](ekran-goruntuleri/02-urunler.png)

### GET /api/urunler/istatistik

```js
fetch(API + "/api/urunler/istatistik").then(goster);
```

![GET /api/urunler/istatistik](ekran-goruntuleri/03-istatistik.png)

### GET /api/urunler/:id

```js
fetch(API + "/api/urunler/2").then(goster);
```

![GET /api/urunler/2](ekran-goruntuleri/04-urun.png)

### POST /api/urunler

```js
fetch(API + "/api/urunler", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ ad: "Espresso", kategori: "kahve", fiyat: 65, aciklama: "Tek shot", vejetaryen: true, stokta: true })
}).then(goster);
```

![POST /api/urunler](ekran-goruntuleri/05-urun-ekle.png)

### PUT /api/urunler/:id

```js
fetch(API + "/api/urunler/21", {
  method: "PUT",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ ad: "Espresso", kategori: "kahve", fiyat: 70, aciklama: "Çift shot", vejetaryen: true, stokta: true })
}).then(goster);
```

![PUT /api/urunler/21](ekran-goruntuleri/06-urun-guncelle.png)

### DELETE /api/urunler/:id

```js
fetch(API + "/api/urunler/21", { method: "DELETE" }).then(goster);
```

![DELETE /api/urunler/21](ekran-goruntuleri/07-urun-sil.png)

### GET /api/siparisler

```js
fetch(API + "/api/siparisler?durum=hazirlaniyor").then(goster);
```

![GET /api/siparisler](ekran-goruntuleri/08-siparisler.png)

### GET /api/siparisler/:id

```js
fetch(API + "/api/siparisler/1").then(goster);
```

![GET /api/siparisler/1](ekran-goruntuleri/09-siparis.png)

### POST /api/siparisler

```js
fetch(API + "/api/siparisler", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ masaNo: 12, kalemler: [{ urunId: 6, adet: 2 }, { urunId: 11, adet: 1 }] })
}).then(goster);
```

![POST /api/siparisler](ekran-goruntuleri/10-siparis-ver.png)

### PUT /api/siparisler/:id

```js
fetch(API + "/api/siparisler/1", {
  method: "PUT",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ durum: "hazir" })
}).then(goster);
```

![PUT /api/siparisler/1](ekran-goruntuleri/11-siparis-durum.png)

### DELETE /api/siparisler/:id

```js
fetch(API + "/api/siparisler/2", { method: "DELETE" }).then(goster);
```

![DELETE /api/siparisler/2](ekran-goruntuleri/12-siparis-iptal.png)

## Hatalı isteklerin cevapları

### Denetim hatası (400)

```js
fetch(API + "/api/urunler", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ ad: "x", kategori: "kahve", fiyat: "85", aciklama: "", vejetaryen: true, stokta: true })
}).then(goster);
```

![Denetim hatası](ekran-goruntuleri/13-hata-denetim-400.png)

### Bulunamayan kayıt (404)

```js
fetch(API + "/api/urunler/999").then(goster);
```

![Bulunamayan kayıt](ekran-goruntuleri/14-hata-bulunamadi-404.png)

### Geçersiz durum geçişi (400)

```js
fetch(API + "/api/siparisler/1", {
  method: "PUT",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ durum: "hazirlaniyor" })
}).then(goster);
```

![Geçersiz durum geçişi](ekran-goruntuleri/15-hata-durum-400.png)

### Tanımlanmamış adres (404)

```js
fetch(API + "/api/kahveler").then(goster);
```

![Tanımlanmamış adres](ekran-goruntuleri/16-hata-adres-404.png)
