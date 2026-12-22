# Dalga Kafe – Kafe Sipariş Sistemi

**Ders:** BPR103 Web Tasarımı ve Kodlama  
**Ödev:** 2  
**Öğrenci:** Yağmur Kaya – 260053027

Dalga Kafe, müşterilerin menüyü inceleyip masalarından sipariş verebildiği bir web uygulamasıdır. Yönetim ekranında ürünler ve siparişler görüntülenir. Veriler Node.js ile hazırlanmış bir API tarafından JSON dosyalarında saklanır.

## Özellikler

- Ürünleri kategoriye, ada, stok durumuna ve vejetaryen seçeneğine göre filtreleme; fiyata göre sıralama.
- Sepete ürün ekleme, masa numarasıyla sipariş verme ve sipariş durumunu takip etme.
- Yönetim ekranından ürün ekleme, düzenleme ve silme; sipariş durumlarını güncelleme.
- Ürün istatistiklerini gösterme ve erişilebildiğinde döviz kurlarına göre yaklaşık fiyatları görüntüleme.

## Kullanılan teknolojiler

HTML, CSS ve JavaScript; ön yüzde Vite ve `canvas-confetti`, sunucu tarafında Node.js, Express ve CORS kullanılır. Ürün ve sipariş verileri JSON dosyalarında tutulur.

## Dosya yapısı

| Dosya veya klasör | Açıklama |
| --- | --- |
| `web/index.html` | Müşteri ve yönetim ekranlarının HTML yapısı |
| `web/src/style.css` | Uygulamanın CSS tasarımı |
| `web/src/main.js` | Ön yüzün giriş noktası ve sekme yönetimi |
| `web/src/musteri.js` | Menü, sepet ve sipariş işlemleri |
| `web/src/yonetim.js` | Yönetim ekranındaki ürün ve sipariş işlemleri |
| `web/src/api.js`, `config.js`, `doviz.js`, `ekran.js` | API istekleri, ayarlar, döviz ve ekran yardımcıları |
| `api/server.js` | API yolları ve sunucu |
| `api/denetim.js`, `api/depo.js` | Veri doğrulama ve JSON okuma/yazma |
| `api/urunler.json`, `api/siparisler.json` | Ürün ve sipariş verileri |
| `docs/` | Ön yüzün derlenmiş dosyaları |
| `package.json`, `package-lock.json` | API bağımlılıkları ve komutları; `web/` içindekiler ön yüze aittir |

JavaScript kodu birden fazla modüle ayrılmıştır. Uygulama için `web/src/` klasöründeki dosyaları birlikte kullanın.

## Bilgisayarda çalıştırma

Node.js 24 ve npm kurulu olmalıdır. Proje ZIP dosyasını çıkarın ve proje klasöründe iki ayrı terminal açın.

**1. API sunucusu:** İlk terminalde proje kökünde şu komutları çalıştırın:

```bash
npm install
npm run dev
```

API varsayılan olarak `http://localhost:3000` adresinde başlar.

**2. Web uygulaması:** İkinci terminalde proje kökünden şu komutları çalıştırın:

```bash
cd web
npm install
npm run dev
```

Tarayıcıda terminalin gösterdiği adresi açın; varsayılan adres `http://localhost:5173` olur. Geliştirme ortamındaki web uygulaması yerel API'ye bağlandığı için iki terminalin de açık kalması gerekir. Projeyi doğrudan HTML dosyasına çift tıklayarak açmak yerine Vite komutuyla başlatın.

## API yollarından örnekler

| Yöntem | Yol | İşlem |
| --- | --- | --- |
| GET | `/api/urunler` | Ürünleri listeleme ve filtreleme |
| GET | `/api/urunler/istatistik` | Ürün istatistikleri |
| POST | `/api/urunler` | Ürün ekleme |
| PUT / DELETE | `/api/urunler/:id` | Ürün güncelleme veya silme |
| GET / POST | `/api/siparisler` | Siparişleri listeleme veya yeni sipariş oluşturma |
| GET / PUT / DELETE | `/api/siparisler/:id` | Sipariş sorgulama, durum güncelleme veya iptal |

İstek gövdeleri ve diğer ayrıntılar [API açıklamasında](api/README.md), ön yüz özellikleri ise [web açıklamasında](web/README.md) yer alır.

## Yayın için derleme

`web` klasöründe `npm run build` çalıştırıldığında derlenen dosyalar proje kökündeki `docs/` klasörüne yazılır. GitHub Pages kullanılacaksa kaynak olarak `main` dalındaki `/docs` seçilebilir.

Yayındaki API adresi `web/src/config.js` dosyasındadır. API'nin izin verdiği web adresleri `api/server.js` içindeki `IZINLI_KOKENLER` dizisindedir; yayın adresinize göre bu ayarları kontrol edin. JSON dosyalarına yazılan verilerin kalıcılığı, kullanılan sunucunun disk özelliklerine bağlıdır.

**Not:** Kaynak arşivindeki ekran görüntüsü klasörlerinde görsel bulunmuyordu; bu nedenle ilgili README dosyalarındaki ekran görüntüsü bağlantıları henüz çalışmayabilir.
