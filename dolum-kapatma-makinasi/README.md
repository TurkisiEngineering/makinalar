# Döner tablalı şişe dolum ve kapak kapatma makinası

[← Bütün makinalar](../README.md)

Saatte 7200 şişe hedefiyle tasarlanmış, sürekli döner bir dolum ve kapak kapatma makinası. 24 dolum istasyonu ve 8 kapatma başlığı var. Bütün imalat parçaları ve montajlar SolidWorks 2024 dosyası olarak bu klasörde.

![Çalışan makina](gorseller/calisan-makina-720.gif)

<sub>Animasyon Blender'da hazırlandı. İçi görünsün diye koruma kabini gizlendi. Renkler temsilidir; şişe ve kapaklar yalnız görselde var. Daha net hali: [video](gorseller/calisan-makina.mp4), [büyük GIF](gorseller/calisan-makina.gif)</sub>

## Makina

| Özellik | Değer |
|---|---|
| Kapasite | 7200 şişe/saat (tasarım hedefi, denenmedi) |
| Şişe | 250 ml, Ø60 × 150 mm (varsayım) |
| Kapak | Ø28 vidalı, dış ölçü Ø31 × 18 mm (varsayım) |
| Dolum | 24 istasyon, sabit kamdan sürülen Ø63 piston |
| Kapatma | 8 başlık, manyetik tork kavraması |
| Ana tahrik | 0,75 kW motor-redüktör, dişli ve triger kayış |
| Dış ölçü | 3414 × 2220 × 1934 mm (modelde, kapılar kapalı) |
| Başlıca malzemeler | AISI 304 gövde, sıvıya değen metal imalat parçalarında AISI 316L, POM yıldız ve helezon |

**Şişenin yolu:** bant → helezon → giriş yıldızı → dolum karuseli → aktarma yıldızı (kapak burada alınır) → kapatma karuseli → çıkış yıldızı → bant. Şişe yol boyunca hiç durmaz.

## Patlatılmış görünüş

![Patlatılmış görünüş](gorseller/patlatilmis-yatay.jpg)

[Dikey hali](gorseller/patlatilmis-dikey.jpg)

## Klasörler

| Klasör | İmalat parçası (çeşit) | Montaj |
|---|---|---|
| [00 - Ana Montaj](cizimler/00%20-%20Ana%20Montaj) | – | 1 |
| [01 - Şase Grubu](cizimler/01%20-%20Şase%20Grubu) | 45 | 1 |
| [02 - Dolum Karuseli](cizimler/02%20-%20Dolum%20Karuseli) | 45 | 4 |
| [03 - Kapatma Karuseli](cizimler/03%20-%20Kapatma%20Karuseli) | 35 | 4 |
| [04 - Kapak Besleme Grubu](cizimler/04%20-%20Kapak%20Besleme%20Grubu) | 22 | 1 |
| [05 - Şişe Aktarma ve Helezon](cizimler/05%20-%20Şişe%20Aktarma%20ve%20Helezon) | 37 | 6 |
| [06 - Konveyör Grubu](cizimler/06%20-%20Konveyör%20Grubu) | 32 | 1 |
| [07 - Ana Tahrik Grubu](cizimler/07%20-%20Ana%20Tahrik%20Grubu) | 45 | 9 |
| [08 - Koruma Kabini](cizimler/08%20-%20Koruma%20Kabini) | 52 | 1 |
| **Toplam** | **313** | **28** |

- [Sarf Malzemeler](cizimler/Sarf%20Malzemeler): cıvata, rulman, motor, sensör gibi hazır parçalar. Bir kısmı üreticilerin paylaştığı modeller, bir kısmı sade temsil.
- [Malzeme Listesi.xlsx](cizimler/Malzeme%20Listesi/Malzeme%20Listesi.xlsx): imalat parçaları, satın alınanlar ve bağlantı elemanları.

## Nasıl açılır?

1. Depoyu indirin. Klasör düzenini ve dosya adlarını değiştirmeyin, montajlar parçaları bu düzenle bulur.
2. SolidWorks 2024 ya da daha yeni bir sürümle `cizimler/00 - Ana Montaj/261224-008 Dolum ve Kapatma Makinası.SLDASM` dosyasını açın.

Ana montajın iki konfigürasyonu var: `Çalışma` sabittir. `Serbest` konumunda karuseller, yıldızlar ve helezon elle döndürülebilir; birbirlerini çevirmezler.

## Nasıl yapıldı?

3B modelleri yapay zekâ asistanı Claude, SolidWorks'ün programlama arayüzü (COM API) üzerinden betiklerle yaptı. İstekleri ve ana kararları [Ahmet Talha Olmuştur](https://github.com/Olmustur) verdi.

## Not

Bu bir deneme tasarımıdır, imalata hazır değildir. Şişe ve kapak ölçüleri varsayımdır, bazı hazır ürünler seçilmemiştir ve risk değerlendirmesi yapılmamıştır. Teknik resim yoktur.

Kablo, hortum, conta, kapı switchleri, ekran, butonlar, ikaz lambası, ayar ayakları, ürün giriş vanası ve pano içi elemanlar montajda yer almaz. Tam döküm malzeme listesinin "Modelde" sütunundadır.
