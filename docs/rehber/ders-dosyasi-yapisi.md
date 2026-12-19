# Örnek ders dosyalarının yapısı

Her `.ggb` ortaokul matematiğinde tek bir konuyu 5 aşamada işler (bazı dosyalar bilerek daha sade: 3 aşamalı ya da tek sahneli).

| Aşama | Amaç |
|---|---|
| Ön bilgi | Öğrenci gerekli bilgiyi sorularla yoklar |
| Keşfet | Sürgü ve noktalarla konuyu kendisi bulur |
| Açıklama | Kural yazılır. **Öğretmen** onay kutusuyla müdahale notu açılır |
| Alıştırma | Giriş kutularına cevap yazılır, anında geri bildirim gelir |
| Değerlendirme | Puan ve sonuç metni |

## Düğme mekanizması
Gizli bir sayı olan `asama` hangi aşamada olunduğunu tutar. Aşama düğmeleri (`dugme1`...), **İleri »** ve **Baştan başla** bu sayıyı değiştirir. Metinler `asama == k` koşuluyla görünür.

Düğme betiği GeoGebra dosyasında şu biçimdedir:

```xml
<element type="button" label="dugme2">
  <javascript val="ggbApplet.setValue(&quot;asama&quot;, 2);"/>
</element>
```

Betikleme için `<scripting blocked="false" disabled="false"/>` satırı `<construction>` öncesinde bulunur.

## Konular (20)
Açıların toplamı, dış açı, paralelkenar ve üçgen alanı, dikdörtgen, çember ve π, daire alanı, Pisagor, öteleme, yansıma, dönme, y = mx + n, kesirler, yüzde, tam sayılar, aritmetik ortalama, tümler ve bütünler açılar, simetri doğrusu, tam kare sayılar, denklem kurma.

## Sorun giderme
Düğmeler çalışmazsa [SSS](sss.md) sayfasına bak.
