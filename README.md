# GeoGebra Atölyem

**Öğretmenler için GeoGebra çalışma tezgâhı.** Öğrencilerin `.ggb` dosyalarını yükle, rubrikle puanla, rapor al, dosyaları çözümle ve sürümleri karşılaştır. Kurulum yok, hesap yok: tek bir HTML dosyası, tarayıcıda çalışır.

**Canlı site:** https://okingchaos.github.io/GeoGebra-Atolyem/

![Ana ekran](docs/ekran-goruntuleri/01-ana-ekran.png)

## Tanıtım videosu

[Tanıtım videosunu izle (MP4, 73 sn)](docs/video/tanitim-videosu.mp4)

| Örnek sınıfı yükle | Puanla ve rapor al |
|---|---|
| ![](docs/gif/ornek-sinif-yukleme.gif) | ![](docs/gif/puanlama-ve-rapor.gif) |
| **Dosya analizi** | **Sürüm karşılaştırma** |
| ![](docs/gif/analiz-bolumleri.gif) | ![](docs/gif/karsilastirma.gif) |

## Neler yapabilir?

| Sekme | Ne işe yarar |
|---|---|
| **Çalışmalar** | Birden çok `.ggb` ya da hepsini içeren bir `.zip` yükle. Dosya adından öğrenci numarası ve adı eşleşir. Her öğrenci için kart, puan ve rapor oluşur. |
| **Sınıflar** | Sınıf listelerini kaydet, düzenle, yeniden kullan. |
| **Rubrik** | Hazır rubrikleri kullan ya da kendi ölçütlerini ve ağırlıklarını yaz. |
| **Tasarla / Geliştir** | Etkinlik tasarlarken kontrol listesi ve öneriler al. |
| **Analiz** | Tek bir dosyanın nesnelerini, bağımlılıklarını, düğmelerini ve betiklerini bölüm bölüm incele. |
| **Karşılaştır** | Aynı etkinliğin iki sürümünü yan yana koy, farkları gör. |
| **Kayıtlarım** | Önceki çalışmalar ve raporlar. |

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
docs/ekran-goruntuleri/   15 ekran görüntüsü
docs/gif/             Hareketli anlatımlar
docs/video/           Tanıtım videosu
docs/rehber/          Rehberler (yayınlama, rubrik, ders yapısı, SSS)
ornek-dosyalar/       Örnek .ggb dosyaları
ornek-ciktilar/       Örnek raporlar
.github/              Hata bildirimi ve öneri şablonları
```

## Gizlilik

Dosyalar tarayıcında işlenir, bir sunucuya gönderilmez. Depoya **asla** API anahtarı yazma. Ayrıntı: [SECURITY.md](SECURITY.md)

## Bilinen sınırlar

- Web sürümünde yapay zekâ özellikleri kapalıdır (yakında).
- PDF çıktısı bazı tarayıcılarda farklı görünebilir. Sorun görürsen Word çıktısını kullan.
- Örnek ders dosyalarındaki düğmeler GeoGebra Classic/Web'de betikleme açıkken çalışır. Çalışmazsa [SSS](docs/rehber/sss.md) sayfasına bak.

## Katkı

[CONTRIBUTING.md](CONTRIBUTING.md) dosyasına bak. Hata ve öneriler için **Issues** sekmesini kullan.

## Lisans

MIT. Ayrıntı: [LICENSE](LICENSE)
