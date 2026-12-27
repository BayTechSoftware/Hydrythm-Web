---
title: Widget rehberi
description: Cora Mobile panosundaki her widget: sayı stilleri, gösterge ve grafikten birleşik, dozaj, priz ve cihaz kutucuklarına.
section: Cora Mobile
reviewed: 2026-12-22
order: 9
group: Your dashboard
---

Widget, panonuzdaki bir kutucuktur ve tek bir şeyi gösterir. Bu sayfa her türü ve onda neleri ayarlayabileceğinizi anlatır.

Widget'ları [pano düzenleyicisinde](/help/mobile-dashboard-editing) ekler ve yerleştirirsiniz. Ayarlarını açmak için orada bir widget'a dokunun: bir metrik için **Tür** ve **Parametre**, diğerleri için priz ya da cihaz, ardından **Genişlik** ve **Yükseklik**, bir grafik için de **Zaman aralığı**.

![Cora Mobile'da bir widget'ın ayarlar sayfası](img/mobile-widget-config.webp "Bir widget'ın ayarlarının alt yarısı: parametre, genişlik, yükseklik ve zaman aralığı, ardından Kaldır ve Bitti.")

## Widget türleri {#the-widget-types}

| Tür | Ne gösterir |
|---|---|
| **Temel**, **Aralık**, **Eğilim**, **Değişim**, **Ayrıntılı** | Sayı olarak tek bir ölçüm, beş stilde |
| **Gösterge** | Bir ölçek üzerinde ölçüm |
| **Grafik** | Seçtiğiniz bir zaman aralığında eğilim |
| **Durum** | Düz yazı olarak ölçüm |
| **Birleşik** | Tek kutucukta birkaç ölçüm |
| **Dozaj** | Dozaj kafalarınız tek kutucukta |
| **Priz** | Üç konumlu bir kontrol: Otomatik, Kapalı, Açık |
| **Meross** | Tek bir Meross prizi: Açık ya da Kapalı ve bir sonraki zamanlaması |
| **ReefBeat** | Kendi özetiyle tek bir Red Sea ünitesi |
| **Apex modülü** | Trident ya da DŌS gibi takılı tek bir Apex modülü |
| **Jecod** | Modu ve yoğunluğuyla tek bir Jecod pompası |
| **Hydor** | Cora'nın en son ayarladığını gösteren tek bir Hydor Koralia pompası |
| **Radion** | Tek bir EcoTech Radion ışığı, bağlı bir Radion ağı, bir GNC ışığı ya da bir ATI Straton X ışığı |
| **Versa** | Kafalarıyla tek bir EcoTech Versa dozaj pompası |
| **Kamera** | Kameralarınızdan birinin canlı görüntüsü, en fazla üç sütun genişliğinde ve iki satır yüksekliğinde |

**Priz**'den sonra listelenen kutucuklar **cihaz** kutucuklarıdır. Her biri bir parametreye değil bir ekipmana aittir ve o ünite ne bildiriyorsa onu gösterir. Cora Max'te ayrıca Cora Max'te eklediğiniz bir **Sahne** kutucuğu vardır. [Cora Max panosunu düzenleme](/help/max-dashboard-editing) sayfasına bakın.

Bu kutucukları ancak cihaza sahip olduğunuzda görürsünüz. Radion, Versa, Hydor, GNC ve ATI kutucuklarını pano düzenleyicisinde **Işık**, **Dalga pompası**, **Pompa**, **Skimmer** ya da **Dozaj pompası** altından eklersiniz. Meross prizi **Priz** ile eklenir.

## Boyut {#sizing}

**Genişlik** ve **Yükseklik** her biri **1×** ya da **2×** olabilir, yani bir widget bir ya da iki hücre genişliğinde ve bir ya da iki hücre yüksekliğindedir. **Birleşik** ve **Dozaj** kutucukları pano kadar geniş olabilir. Bir kamera **3×** genişliğe kadar çıkabilir. Grafik ve birleşik kutucuklar en az iki hücre genişliğindedir.

## Parametre widget'ı neler gösterir {#what-a-parameter-widget-shows}

Bir parametre kutucuğu parametrenin adını ve son değeri gösterir. Aralıktaki bir ölçümde uyarı yoktur. Bakılması gereken bir ölçüm kutucuğu turuncuya ya da kırmızıya çevirir ve **Sınıra yakın** ya da **Hedefin üstünde** gibi nedenini yazar. [Renkler](/help/mobile-dashboard#colours) bölümüne bakın.

Ölçüm 15 dakikadan eski olunca kutucuk `1 sa` ya da `2 g` gibi yaşını da gösterir. Ayrıntılar [Panonuzu okuma](/help/mobile-dashboard#how-to-read-a-parameter-widget) sayfasında.

Bir parametre widget'ının kendine ait aralık ya da kaynak ayarı yoktur. Aralık akvaryumun uyarı eşiklerinden (panoda widget'a uzun basın), kaynak da [Parametre Eşlemesi](/help/mobile-probes)'nden gelir. Tüm geçmişini, onu bildiren her kaynağı ve uyarı bandınızı görmek için panoda widget'a dokunun.

## Sayı kutucukları {#value}

Sayı kutucuğu ölçümü büyük yazıyla gösterir. Bir stil seçin:

| Stil | Sayıya ne ekler |
|---|---|
| **Temel** | Hiçbir şey. Yalnızca değer ve varsa uyarı |
| **Aralık** | Değerin hedefinize göre nerede durduğunu gösteren bir çubuk |
| **Eğilim** | Ne kadar değiştiği ve küçük bir grafik |
| **Değişim** | Büyük yazıyla değişim ve hangi değerden geldiği |
| **Ayrıntılı** | En düşük, en yüksek, ortalama ve hedefi gösteren daha büyük bir grafik |

Test kiti ve laboratuvar sonuçları bir önceki testle karşılaştırılır. Problar ve otomatik test cihazları 24 saat öncesiyle karşılaştırılır.

Küçük bir kutucuk daha az şey gösterir. **Ayrıntılı** için iki hücre genişliğinde ve iki hücre yüksekliğinde bir kutucuk gerekir, yer yoksa **Eğilim** olarak görünür. Aralık yoksa **Aralık** da **Eğilim** olarak görünür. 4 sütunlu pano gibi dar bir kutucukta yalnızca adı, değeri ve birimi görebilirsiniz.

## Gösterge {#gauge}

Gösterge, değerin bir ölçekte nerede durduğunu gösterir. Büyük bir kutucuk ortasında değer olan bir yay çizer. Küçük bir kutucuk değeri, altında ince bir çubukla gösterir. Değer o sınıra yaklaştığında ya da geçtiğinde ölçeğin ucunda kırmızı işaretler görünür. Aralık yoksa işaret de yoktur.

Aktif olarak yönettiğiniz parametreler için kullanın, alkalinite, pH, tuzluluk ya da sıcaklık gibi.

## Grafik {#graph}

Grafik, seçtiğiniz zaman aralığı boyunca küçük bir çizgi grafiktir: 1 sa, 6 sa, 24 sa, 7 g, 30 g ya da 1 y. En yüksek ve en düşük değeri işaretler ve güncel değeri yazar.

Test ettiğiniz bir parametrede (Trident ya da test kitiyle) çizgi gerçek testlerinizi birleştirir. Aralıkta yalnızca bir test varsa çizgi ondan önceki testten gelir ve en yüksek ya da en düşük değer işaretlenmez. Aralıkta hiç test yoksa ya da tek bir testi bağlayacak daha önce bir şey yoksa kutucukta çizgi yerine **Toplanıyor…** yazar.

Değişen her şey için kullanın, gün içinde pH, sıcak havalarda sıcaklık ya da dozlar arasında alkalinite gibi.

Grafik her zaman **en az iki hücre genişliğindedir**. Tek hücreye sıkıştırılmış bir çizgi grafik size hiçbir şey söylemez, bu yüzden düzenleyici buna izin vermez.

:::note Parametreye uyan zaman aralığını seçin
pH günlük bir döngüyle iner çıkar, bu yüzden 24 saat size deseni gösterir. Alkalinite günler içinde değişir, bu yüzden 7 ya da 30 gün çok daha fazlasını söyler.
:::

## Durum {#status}

Ölçümü düz yazı olarak gösterir. Bakmak gerektiğinde **Sınıra yakın** ya da **Hedef dışı** yazar. İşe yarar bir gösterge aralığı olmayan bir parametre için kullanın.

## Birleşik {#combined}

Birkaç ölçüm için tek kutucuk. Geçmişini açmak için bir ölçüme dokunun.

- **Su kimyası**: alkalinite, kalsiyum ve magnezyum.
- **Besinler**: nitrat ve fosfat.
- **Sıcaklık**: son 24 saat, grafiğin altında ısıtıcınızın, soğutucunuzun ya da fanınızın ne zaman açık olduğunu gösteren bir satırla. Kutucuğun ayarlarında **Isıtma ve soğutma** altından her prizin doğru adlandırıldığını kontrol edin.
- **pH ve oda CO₂**: ikisi tek grafikte. Akvaryum oda CO₂'sini ölçüyorsa sunulur.

## Dozaj {#dosing-tile}

Akvaryumdaki Apex DŌS, ReefDose ya da Jecod dozaj pompalarınızın kafaları için tek kutucuk.

- Dolu çubuk, pompanın verdiğini bildirdiği miktardır.
- Siyah işaret, programın şu an nerede olması gerektiğini gösterir.
- Kesik çizgili boş çubuk, dozaj pompasının teslimatı bildirmediği anlamına gelir. Planlanan bir doz hiçbir zaman verilmiş gibi gösterilmez.

Mavi programda, turuncu azalıyor demektir. Kırmızı ise kaçırılan bir doz, boş bir kap ya da bir arızadır. Kutucuk nedenini yazar. Dozaj pompası bildiriyorsa bir sonraki dozu ve kalan miktarı da gösterir.

Kutucuk yalnızca dozaj pompasının bildirdiğini gösterir. Sıvının akvaryuma gerçekten ulaşıp ulaşmadığını bilemez, bu yüzden kaplarınızı kontrol edin ve suyunuzu her zamanki gibi test edin.

Kutucuğun ayarlarında kafaları sıralayabilir ve bazılarını gizleyebilirsiniz.

## Priz {#outlet}

Bir priz için, örneğin bir Apex prizi için, üç konumlu bir anahtardır: **Otomatik**, **Kapalı** ve **Açık**. Hangi prizi kontrol edeceğini siz seçersiniz.

- **Otomatik**, prizi normalde onu yöneten şeye geri verir. Bu bir zamanlama, bir kural ya da bağlı olduğu kontrolör olabilir.
- **Kapalı** ve **Açık** elle yapılan geçersiz kılmalardır. Siz geri değiştirene kadar öyle kalırlar.

:::warning Elle yapılan geçersiz kılmaların etkisi geçmez
Kapalı, siz Otomatik'e geri alana kadar kapalı demektir. Akvaryumda çalışmak için ana pompayı kapattıysanız işiniz bitince onu Otomatik'e geri alın. Cora bunu sizin yerinize yapmaz.
:::

## ReefBeat {#reefbeat}

Bütün bir ekipman için tek bir kutucuktur. Tek bir parametre yerine ünitenin kendi özetini gösterir, örneğin bir ATO'nun durumu ve deposu, bir dozaj pompasının kafaları ya da bir mat rulosunun kaç günü kaldığı. Hangi cihazı göstereceğini siz seçersiniz.

Hangi cihazların kutucuğu olabileceği neleri bağladığınıza bağlıdır. [Ekipmanınızı bağlama](/help/mobile-connections) sayfasına bakın.

## Dozaj pompası kutucukları {#doser-tiles}

Bir dozaj pompasının (Apex DŌS, EcoTech Versa ya da ReefDose) kutucuğu her kafa için bir satır gösterir. Bir kafa adı hiçbir zaman okunabilir boyutun altına küçültülmez. Uzun bir kutucukta satır iki satır kaplar: ilkinde ad, ikincisinde kalan miktar, örneğin *40g* ve *2.8 L*. Kısa bir kutucukta ayrıntı satırı çıkarılır ve ad okunabilir kalır.

Neyin önce geleceğini **Kalanı şu şekilde göster** ile ayarlayın: **Gün** ya da **Mililitre (mL)**. Kendi adı olmayan bir ReefDose kafası, cihaz adı, ardından "kafa" ve numarasıyla gösterilir. Jecod dozaj pompası kutucuğu salt okunurdur ve günlük planı gösterir, çünkü Jecod şişede ne kadar kaldığını bildirmez.

Birden fazla kafası olan bir Versa tabanı, örneğin bir VX-4, tıpkı bir ReefDose gibi tek bir kutucuk olabilir. Düzenleyicide **Dozaj pompası** altında tabanın adını ve kafa sayısını taşıyan girişi seç, örneğin *Versa tabanı (4 kafa)*. Kutucuk tabanın adını ve her kafa için bir satır gösterir: kalan miktar ve kafanın bugün hedefine göre ne kadar dozladığı, örneğin *5 / 12 mL*. Hedef, kafanın o günkü kendi programıdır. Adın yanındaki rozet, bakılması gereken kafaları sayar. Sayfasını açmak için bir kafaya dokun.
