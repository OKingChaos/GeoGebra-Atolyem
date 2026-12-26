# Sınıf platformu (gösterim modu)

Site "GeoGebra Sınıfım" adlı bir sınıf platformuyla açılır. Önceki araç **GeoGebra Analizi** bölümü olarak durur. Hesapsız kullanmak için giriş ekranındaki bağlantıya tıkla.

## Öğretmen
- **Panel:** okul adı bandı, sınıf ve öğrenci sayıları, onay bekleyen davetler, renkli sınıf kartları, haber panosu, son teslimler.
- **Sınıflarım:** sınıf oluştur (kod yok). Her sınıfın sayfasında duyuru ve haber panosu ile öğrenci listesi vardır.
- **Öğrenci ekleme:** e-posta adreslerini yaz (alt alta ya da virgülle; istersen "e-posta Ad Soyad"). Öğrenci onaylayınca hemen katılır. Hesabı olmayan e-posta, öğrenci kayıt olunca davet olarak görünür. Bekleyen davetler "Onay bekleyenler" listesinde, iptal edilebilir.
- **Öğrenciler:** tüm sınıflardaki tüm öğrenciler tek tabloda, sınıf etiketleriyle.
- **Duyurular:** Duyuru ya da Haber yaz, üstte sabitle, sil. Yalnızca öğretmen yazar.
- **Ödevler, Teslimler, Dosyalar:** ödev ver, esas dosya paylaş, teslimleri gör, puan ve geri bildirim yaz, teslimleri tek tıkla GeoGebra Analizi'nde puanla.
- **Profilim:** fotoğraf, renkler, hakkımda; **Sınıf listeleri** ve **Kayıtlarım** da burada (yan menüde kısayolları var).

## Öğrenci
- GitHub profilinden esinlenen profil sayfası: profil kartı, rozetler, "PROFIL.md" kartı, duyurular, yapılacaklar, derslerim, öne çıkan çalışmalar, etkinlik grafiği.
- **Sınıf davetleri:** öğretmen e-postanla seni ekleyince üstte kart çıkar. **Onayla ve katıl** ile hemen katılırsın.
- **Duyurular:** yalnızca kendi sınıflarının panosu görünür; başka sınıfınki görünmez.
- Ödevleri görür, esas dosyayı indirir, GeoGebra bağlantısını ve `.ggb` dosyasını teslim eder.

## Önemli sınır
Bu sürüm **gösterim modudur**. Veriler yalnızca tarayıcıda (localStorage) durur; başka cihazdaki öğrenciler sınıfı göremez ve davetler e-postaya gönderilmez. Gerçek kullanım için bir sunucu (örn. Supabase) bağlanmalıdır. Kodda tüm veri işlemleri `DB` nesnesinde toplandı. **API anahtarlarını depoya asla yazma.**

## Demo
Giriş ekranında "Demo öğretmen olarak gir" ya da "Demo öğrenci olarak gir". Demo öğrenciye 8-B sınıfından bekleyen bir davet gelir.

## Tasarım
Öğretmende solda kayar kenar menü (daraltılabilir), öğrencide üst menü ve telefonda alt gezinme çubuğu. Giriş için kayan panel, yükleniyor animasyonu, karşılama turu, ipucu kartı. Arka planda yalnızca matematik yağmuru vardır.
