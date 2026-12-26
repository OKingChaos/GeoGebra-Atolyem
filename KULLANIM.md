# Adım adım kullanım

## 1. Siteyi aç
https://okingchaos.github.io/GeoGebra-At-lyem/

Giriş ekranından öğretmen ya da öğrenci olarak girersin (demo hesaplar hazırdır) ya da **Hesapsız GeoGebra Analizi'ni aç** bağlantısıyla doğrudan analiz aracına geçersin. Analiz aracında beş sekme vardır. Sağ üstteki düğmeyle açık ve koyu tema arasında geçebilirsin.

![Ana ekran](docs/ekran-goruntuleri/01-ana-ekran.png)

## 2. Örnek sınıfla dene
**Çalışmalar** sekmesinde **Örnek dosyalarla dene** düğmesine bas. 40 öğrenci ve 40 etkinlik yüklenir.

![Örnek sınıf](docs/ekran-goruntuleri/02-calismalar-ornek-sinif.png)

## 3. Kendi dosyalarını yükle
1. **Proje adı** yaz.
2. **Sınıf listesi** seç (yoksa **Sınıfları yönet** ile oluştur).
3. **Rubrik** seç ya da düzenle.
4. İstersen **Esas dosya** ekle (öğretmenin kendi örnek çözümü).
5. **Ödev bilgileri**: veriliş ve teslim tarihini gir. Geç teslim otomatik görünür.
6. Dosyaları bırak. Dosya adı şu biçimde olmalı: `numara Ad Soyad Proje Adı.ggb`, örnek: `240301001 Ayşe Yılmaz Etkinlik.ggb`. Hepsini tek bir `.zip` içinde de yükleyebilirsin.

## 4. Kartları oku
Her kartta öğrenci adı, puan ve teslim durumu görünür.

![Kartlar](docs/ekran-goruntuleri/03-ogrenci-kartlari.png)

## 5. Öğrenci penceresi ve rapor
Karta tıkla. Rubrik ölçütlerini, bulunan nesneleri ve notları görürsün. **Rapor** menüsünden Word, görsel ya da PDF al; özgün `.ggb` dosyasını da buradan indirebilirsin.

![Öğrenci penceresi](docs/ekran-goruntuleri/04-ogrenci-penceresi.png)
![Rapor menüsü](docs/ekran-goruntuleri/05-rapor-menusu.png)

## 6. Sınıf listeleri
Sınıf listeleri ve Kayıtlarım artık öğretmenin **Profilim** sayfasında (yan menüde "Sınıf listeleri" ve "Kayıtlarım").

![Sınıf listeleri](docs/ekran-goruntuleri/06-siniflar.png)

Liste biçimi: her satıra `numara Ad Soyad`.

## 7. Rubrik
Ölçütleri ve ağırlıkları değiştir. Toplam 100 olmalıdır.

![Rubrik](docs/ekran-goruntuleri/07-rubrik.png)
![Rubrik ayrıntıları](docs/ekran-goruntuleri/08-rubrik-ayrintilar.png)

Ayrıntı: [docs/rehber/rubrik-rehberi.md](docs/rehber/rubrik-rehberi.md)

## 8. Tasarla / Geliştir
![Tasarla](docs/ekran-goruntuleri/13-tasarla-gelistir.png)

## 9. Analiz
Tek bir `.ggb` dosyası yükle. Dosyadaki nesneler, düğmeler, betikler ve yapı bölüm bölüm açıklanır. Bölüm başlığına dokununca bölüm kapanır ve açılır.

![Analiz](docs/ekran-goruntuleri/09-analiz.png)
![Analiz bölümleri](docs/ekran-goruntuleri/10-analiz-bolumler.png)

## 10. Karşılaştır
İki sürümü yükle. Eklenen, silinen ve değişen nesneler listelenir.

![Karşılaştır](docs/ekran-goruntuleri/11-karsilastir.png)
![Ayrıntı](docs/ekran-goruntuleri/12-karsilastir-ayrintilar.png)

## 11. Karanlık tema ve telefon
![Koyu tema](docs/ekran-goruntuleri/14-koyu-tema.png)
![Telefon](docs/ekran-goruntuleri/15-telefon.png)

## 12. Sınıf platformu
1. Giriş ekranında **Demo öğretmen olarak gir**.
2. **Sınıflarım**'dan bir sınıfa gir. Sağdaki kutuya e-posta adreslerini yaz, **Davet gönder**'e bas. Kod yoktur.
3. Aynı sayfadan **Duyuru** ya da **Haber** yaz. Yalnızca sen yazarsın, yalnızca o sınıfın öğrencileri görür.
4. **Çıkış yap**, sonra **Demo öğrenci olarak gir**: üstte "Sınıf davetleri" kartı çıkar. **Onayla ve katıl**'a basınca öğrenci hemen sınıfta olur.

![Giriş](docs/ekran-goruntuleri/16-giris-ekrani.png)
![Öğretmen paneli](docs/ekran-goruntuleri/17-ogretmen-paneli.png)
![Sınıf sayfası](docs/ekran-goruntuleri/18-sinif-sayfasi.png)

## 13. Yapım dökümü ve öğretmen kodu
Çalışmalar sekmesinde bir öğrenci kartına tıkla, **Yapım dökümü ve öğretmen kodu** bölümünü aç. Dört sıralama düğmesiyle (İnşa sırası, Bağımlılık, Nesne tipi, Katman) giriş çubuğuna yazılacak satırları gör. **Öğretmen kodunu kopyala**, **.js indir** ya da **Hazır .ggb indir**.

Kodu kullanmak: temiz GeoGebra sayfasında Düğme aracıyla bir düğme çiz, Özellikler > Betik > Tıklanınca > JavaScript alanına yapıştır, düğmeye bas. Ayrıntı: [docs/rehber/ogretmen-araci.md](docs/rehber/ogretmen-araci.md)

![Yapım dökümü](docs/ekran-goruntuleri/21-yapim-dokumu.png)
![Araç çubuğu](docs/ekran-goruntuleri/22-ogretmen-arac-cubugu.png)

## Örnek dosyaları GeoGebra'da açma
1. `ornek-dosyalar/one-cikan/` içinden bir `.ggb` indir.
2. geogebra.org/classic adresinde **Menü > Aç** ile yükle.
3. Üstteki aşama düğmeleriyle dersi ilerlet. Öğretmen notunu **Öğretmen** kutusuyla aç.
