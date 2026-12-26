# Yapım dökümü ve öğretmen araç çubuğu

## Yapım dökümü (dört sıralama)
Öğrenci penceresindeki **Yapım dökümü ve öğretmen kodu** bölümü, Giriş (Word) belgesi ve Analiz raporu GeoGebra'nın cebir penceresindeki dört sıralamayı verir:

| Sıralama | Ne gösterir |
|---|---|
| **İnşa sırası** | Nesneler oluşturuldukları sırayla. Giriş çubuğuna yukarıdan aşağıya yazarsan aynı çizim çıkar. |
| **Bağımlılık** | Serbest, bağımlı ve yardımcı nesneler; bağımlılık seviyesi. |
| **Nesne tipi** | Nokta, doğru parçası, çember vb. gruplar. |
| **Katman** | Katman 0, 1, 2… |

Her satırda giriş çubuğuna yazılacak metin (örn. `A = (-4, -1)`, `c = Circle(A, B)`), tür, katman ve notlar bulunur. Komutlar İngilizce adlarıyla verilir.

## Öğretmen kodu
Dosyadan üretilen JavaScript, ödevin bütün verisini (her nesne, her nokta, stil bilgisi, görünüm) içinde taşır.
- **Düğme ile kullanım:** temiz sayfada Düğme aracıyla bir düğme çiz, Özellikler > Betik > Tıklanınca > JavaScript alanına kodu yapıştır.
- **Hazır dosya:** "Hazır .ggb indir" ile üretilen dosyayı aç, **Araç çubuğunu aç** düğmesine bas.

Araç çubuğu hafif bir kayma ve belirme hareketiyle açılır, düğmeye tekrar basınca kapanır (hareket azaltma ayarı açıksa hareketsiz). Düğmeler: **Her şeyi kur**, **Adım adım ileri** (her adımda yazılacak giriş gösterilir), **Geri al**, **Temizle**, **Hata analizi**.

## Hata analizi
Açık çizimi koda gömülü esas çözümle karşılaştırır ve sorunları kırmızı ok, daire ve numaralı metinle işaretler; panelde de listeler:
eksik nesne, yanlış tür, yanlış konum ya da değer, elle yerleştirilmiş bağımlı nesne, görünürlük ve katman farkı. İlk 40 hata için ok çizilir. Düğmeye tekrar basınca işaretler kalkar.

Kod esas dosyadan üretildiğinde anlamlıdır. Esas dosya seçilmediyse kod öğrencinin kendi dosyasından üretilir ve hata analizi kendisiyle karşılaştırır.

## Sınırlar
Kod yalnızca sahte bir GeoGebra nesnesiyle denendi. Gerçek GeoGebra'da (web, Classic 6) deneyip sonucu Issue olarak bildirirsen düzeltilir. Eski Classic 5 masaüstünde araç çubuğu açılmaz; yalnızca "kur" işlemi çalışır. Ondalık ayracı noktadır.
