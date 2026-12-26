# GeoGebra Atölyem

**Öğretmenler için GeoGebra sınıf platformu ve çalışma tezgâhı.** Sınıflarını ve öğrencilerini yönet, her sınıfa duyuru ve haber panosu aç, öğrencilerin `.ggb` dosyalarını rubrikle puanla, rapor al, dosyaları çözümle, sürümleri karşılaştır. Kurulum yok: tek bir HTML dosyası, tarayıcıda çalışır.

![GeoGebra Atölyem](docs/ekran-goruntuleri/sosyal-onizleme.png)

**Canlı site:** https://okingchaos.github.io/GeoGebra-Atolyem/

![Ana ekran](docs/ekran-goruntuleri/01-ana-ekran.png)

## Tanıtım videosu

[Tanıtım videosunu izle (MP4, 73 sn)](docs/video/tanitim-videosu.mp4)

| Örnek sınıfı yükle | Puanla ve rapor al |
|---|---|
| ![](docs/gif/ornek-sinif-yukleme.gif) | ![](docs/gif/puanlama-ve-rapor.gif) |
| **Dosya analizi** | **Sürüm karşılaştırma** |
| ![](docs/gif/analiz-bolumleri.gif) | ![](docs/gif/karsilastirma.gif) |

## Bu sayfa nedir?

İki parçadan oluşur:

1. **GeoGebra Sınıfım (sınıf platformu).** Okul sitesi gibi düzenlenmiş bir panel. Öğretmen sınıflarını ve öğrencilerini görür. Her sınıfın kendi **duyuru ve haber panosu** vardır; yalnızca öğretmen yazar, yalnızca o sınıfın öğrencileri okur. Öğrenciler **kodla değil, e-posta ile** eklenir; öğrenci onaylayınca hemen katılır.
2. **GeoGebra Analizi (çalışma tezgâhı).** Öğrenci dosyalarını toplu yükleyip puanlama, raporlama, dosya çözümleme ve sürüm karşılaştırma.

| Öğretmen paneli | Sınıf sayfası ve pano |
|---|---|
| ![](docs/ekran-goruntuleri/17-ogretmen-paneli.png) | ![](docs/ekran-goruntuleri/18-sinif-sayfasi.png) |
| **Öğrenci profili ve davet onayı** | **Öğrencinin duyuru panosu** |
| ![](docs/ekran-goruntuleri/19-ogrenci-profili.png) | ![](docs/ekran-goruntuleri/20-ogrenci-duyurulari.png) |

> Platform şimdilik **gösterim modundadır**: veriler yalnızca tarayıcıda durur, davetler e-postaya gönderilmez. Ayrıntı: [docs/rehber/sinif-platformu.md](docs/rehber/sinif-platformu.md)

## Yapım dökümü ve öğretmen araç çubuğu

Her `.ggb` dosyası için GeoGebra'nın cebir penceresindeki dört sıralama verilir: **İnşa sırası, Bağımlılık, Nesne tipi, Katman**. Her satırda giriş çubuğuna yazılacak metin bulunur; hiç bilmeyen biri satırları sırayla yazarak aynı çizimi elde eder. Aynı döküm Word raporlarına girer.

Dosyadan üretilen **öğretmen kodu** (JavaScript) ödevin bütün verisini içinde taşır. Temiz bir GeoGebra sayfasında bir düğmeye yapıştırınca hafif hareketli bir araç çubuğu açılır:

- **Her şeyi kur:** çizimi tek tıkla oluşturur. **Adım adım ileri / Geri al** ile derste tek tek gösterilir.
- **Hata analizi:** açık çizimi esas çözümle karşılaştırır, eksik nesne, yanlış tür, yanlış konum, elle yerleştirilmiş bağımlı nesne, görünürlük ve katman farklarını oklarla işaretler. Açılıp kapanır.

![Yapım dökümü](docs/ekran-goruntuleri/21-yapim-dokumu.png)

Ayrıntı: [docs/rehber/ogretmen-araci.md](docs/rehber/ogretmen-araci.md). Örnek kod: [`examples/ogretmen_kodu.js`](examples/ogretmen_kodu.js)

## Neler yapabilir?

| Sekme | Ne işe yarar |
|---|---|
| **Çalışmalar** | Birden çok `.ggb` ya da hepsini içeren bir `.zip` yükle. Dosya adından öğrenci numarası ve adı eşleşir. Her öğrenci için kart, puan ve rapor oluşur. |
| **Rubrik** | Hazır rubrikleri kullan ya da kendi ölçütlerini ve ağırlıklarını yaz. |
| **Tasarla / Geliştir** | Etkinlik tasarlarken kontrol listesi ve öneriler al. |
| **Analiz** | Tek bir dosyanın nesnelerini, bağımlılıklarını, düğmelerini ve betiklerini bölüm bölüm incele. |
| **Karşılaştır** | Aynı etkinliğin iki sürümünü yan yana koy, farkları gör. |

**Sınıf listeleri** ve **Kayıtlarım** öğretmenin **Profilim** sayfasındadır (yan menüde kısayolları var).

Raporlar Word (`.docx`), görsel (`.jpg`) ve PDF olarak alınabilir. Karanlık tema ve telefon düzeni vardır.

![Öğrenci kartları](docs/ekran-goruntuleri/03-ogrenci-kartlari.png)

## Hızlı başlangıç

1. Siteyi aç. Hiçbir şey kurmana gerek yok.
2. **Çalışmalar** sekmesinde **Örnek dosyalarla dene** düğmesine bas. 40 kişilik örnek sınıf yüklenir.
3. Bir öğrenci kartına tıkla, puanı ve raporu gör.

Kendi dosyalarınla denemek için adım adım anlatım: [KULLANIM.md](KULLANIM.md)

## Örnek dosyalar

- [`ornek-dosyalar/40-kisilik-ornek-sinif.zip`](ornek-dosyalar/40-kisilik-ornek-sinif.zip): 40 öğrenci, her biri farklı ortaokul matematik konusunda, aşamalı ders etkinliği.
- [`ornek-dosyalar/one-cikan/`](ornek-dosyalar/one-cikan): GeoGebra'da tek tek açıp denemek için 6 seçilmiş dosya.
- [`ornek-ciktilar/`](ornek-ciktilar): Öğrenci raporu, analiz raporu ve karşılaştırma raporu örnekleri.

![40 etkinlik önizlemesi](ornek-dosyalar/onizleme-40-etkinlik.png)

Her ders dosyası 5 aşamalıdır: **Ön bilgi, Keşfet, Açıklama (öğretmen müdahalesi), Alıştırma, Değerlendirme.** Ayrıntı: [docs/rehber/ders-dosyasi-yapisi.md](docs/rehber/ders-dosyasi-yapisi.md)

## Depo yapısı

```
index.html            Uygulamanın kendisi (tek dosya)
favicon.svg, .png      Sekme simgesi
_headers              Netlify için güvenlik başlıkları (GitHub Pages bunu kullanmaz)
.nojekyll             GitHub Pages'in dosyaları olduğu gibi sunmasını sağlar
KULLANIM.md           Adım adım kullanım
CHANGELOG.md          Sürüm geçmişi
docs/ekran-goruntuleri/   Ekran görüntüleri ve sosyal önizleme görseli
docs/gif/             Hareketli anlatımlar
docs/video/           Tanıtım videosu
docs/rehber/          Rehberler (yayınlama, rubrik, ders yapısı, sınıf platformu, öğretmen aracı, SSS)
docs/tanitim.md       Sayfa tanıtımı (kısa ve uzun)
docs/github-ayarlari.md  Depo açıklaması, konular, sosyal önizleme
examples/             Örnek öğretmen kodu
ornek-dosyalar/       Örnek .ggb dosyaları
ornek-ciktilar/       Örnek raporlar
.github/              Hata bildirimi ve öneri şablonları
```

## Gizlilik

Dosyalar tarayıcında işlenir, bir sunucuya gönderilmez. Depoya **asla** API anahtarı yazma. Ayrıntı: [SECURITY.md](SECURITY.md)

## Bilinen sınırlar

- Web sürümünde yapay zekâ özellikleri kapalıdır (yakında).
- Sınıf platformu gösterim modundadır: veriler tarayıcıda durur, davetler e-postaya gitmez. Gerçek çok kullanıcılı kullanım için sunucu gerekir.
- Öğretmen kodu ve hata analizi sahte bir GeoGebra nesnesiyle denendi; gerçek GeoGebra'da denemeniz ve sonucu Issue olarak bildirmeniz çok yardımcı olur.
- PDF çıktısı bazı tarayıcılarda farklı görünebilir. Sorun görürsen Word çıktısını kullan.
- Örnek ders dosyalarındaki düğmeler GeoGebra Classic/Web'de betikleme açıkken çalışır. Çalışmazsa [SSS](docs/rehber/sss.md) sayfasına bak.

## Katkı

[CONTRIBUTING.md](CONTRIBUTING.md) dosyasına bak. Hata ve öneriler için **Issues** sekmesini kullan.

## Lisans

MIT. Ayrıntı: [LICENSE](LICENSE)
