---
title: Kameralar ve Skimmer Gözcüsü
description: Cora'ya bir Wyze, Tapo, Sonoff ya da başka bir RTSP kamera ekleyin, akvaryumunuzu canlı izleyin ve skimmer kabı taşmadan önce uyarı alın.
section: Cora Mobile
reviewed: 2026-11-29
order: 17
group: Equipment
---

Akvaryumunuzu Cora'dan, telefonunuzda ve Cora Max'te görmek ve Skimmer Gözcüsü'nün skimmer kabını izlemesini sağlamak için bir kamera ekleyin. **Cihazlar → Cihaz ekle → Kamera** ile başlayın. Bir kamera akvaryumda bir Cora Max gerektirir, bu yüzden akvaryumda bir tane olana kadar **Kamera** satırında **Cora Max Gerektirir** yazar. Ana cihazı Cora Max olmayan akvaryumda kamera işini (görüntüler, Skimmer Gözcüsü ve kamera kontrolü) akvaryumdaki en düşük numaralı canlı Cora Max yapar, bu yüzden çalışmaya devam eder.

## Kamera ekleme {#adding-a-camera}

1. **Cihazlar → Cihaz ekle → Kamera**'ya, ardından **Kamera ekle**'ye gidin.
2. Türü seçin: Wyze, Tapo, Sonoff ya da **Diğer kamera (RTSP)**.
3. Cora'nın o tür için gösterdiği adımları izleyin. Önce kameranın kendi uygulamasında neyi açmanız gerektiğini söylerler.
4. Adı, akış adresini, kullanıcı adını, şifreyi ve akvaryumu doldurun, sonra **Bağlantıyı test et**'e dokunun. Kamera yanıt verdiğinde **Kamera ekle**'ye dokunun.

Eklerken telefonunuz kamerayla aynı Wi-Fi'de olmalıdır. Adres ev ağınızda olmalıdır ve kullanıcı adını ve şifreyi adrese değil kendi alanlarına girersiniz.

Bir akvaryumda en çok 4 kamera olabilir. Cora Max, eklerken *Bu akvaryumda 4 kameradan 1'i* gösterir, sınırda ise *4 / 4 kamera. Bu akvaryum dolu: yenisini eklemek için bir kamerayı kaldırın.* Telefonunuz aynı sayıyı gösterir.

Wyze, Tapo ve Sonoff kameralar test edildi (Wyze Cam v4, Tapo C120 ve Sonoff Cam S3W). RTSP sunan diğer kameralar da çalışabilir.

| Kamera | Önce bunu açın |
|---|---|
| Wyze | Wyze uygulamasında kamerayı açın, sonra Ayarlar, Gelişmiş Ayarlar, RTSP. RTSP'yi açın, bir kullanıcı adı ve şifre seçin, sonra kamerayı yeniden başlatın. Kameranın 4.52.17 ya da daha yeni bir yazılımı olmalıdır. |
| Tapo | Tapo uygulamasında Ayarlar, Gelişmiş Ayarlar, Kamera Hesabı'nı açın ve bir kullanıcı adı ve şifre oluşturun. Bu sizin TP-Link hesabınız değildir. Bir Tapo kamera Tapo Care, SD kart kaydı ve diğer uygulamalara yayından aynı anda yalnızca ikisini çalıştırabilir. |
| Sonoff | eWeLink'te kamera için RTSP'yi açın ve hesabını ayarlayın. Cora sizin için bir **Sonoff adresi** hazır ayarı doldurur. |
| Diğer kamera (RTSP) | Kameranın uygulamasında RTSP ya da ONVIF'i açın, bir kamera girişi ayarlayın ve kılavuzundaki akış adresini girin. Kameranızın girişi yoksa giriş bilgilerini boş bırakın. |

**Kameranın adresini sabit tutun.** Yönlendiriciniz bir kameraya, örneğin bir elektrik kesintisinden sonra, yeni bir adres verebilir. O zaman Cora kameraya ulaşamaz ve **Video kullanılamıyor** gösterir; kameranın kendi uygulaması ise çalışmaya devam eder. Her türün son kurulum adımı bunu nasıl önleyeceğinizi söyler: Tapo kamerada Ayarlar, Gelişmiş Ayarlar, Ağ Ayarları, Static IP (bazı eski ve pilli modellerde yoktur); sabit IP ayarı olmayan Wyze kamerada adresi yönlendiricinizde rezerve edin (genellikle DHCP rezervasyonu denir); diğer kameralarda kameranın uygulamasında sabit IP ayarlayın ya da adresi yönlendiricide rezerve edin. Adres zaten değiştiyse, kameranın veri göndermeyi bıraktığını söyleyen uyarı kamerayı açar ve **Adresleri düzenle** yeni adresi alır. Bir kamera art arda iki kontrolü kaçırırsa Cora Max onu ev ağınızda arar ve aynı kamerayı bulduğundan eminse yeni adresine kendisi geçer.

## Bir kamerayı değiştirme {#changing-a-camera}

Kamerayı açın ve menüsünü kullanın: **Yeniden adlandır**, **Adresleri düzenle**, **Şifreyi değiştir** ya da **Cihazı kaldır**. Kaldırmak, kayıtlı şifresini da siler.

## İzleme {#watching-it}

![Bir kamera sayfası](img/mobile-camera.webp "Kamera sayfası, üstte görüntü ve altında Skimmer Gözcüsü kartı.")

Bir kamera panonuzda en fazla 3×2 boyutunda bir kutucuk olabilir. [Panonuzu düzenleme](/help/mobile-dashboard-editing) sayfasına bakın. **Tam ekran** ve **Döndür** için onu açın.

Evde, telefonunuz kameranın Wi-Fi'sindeyken Cora **Canlı video**'yu doğrudan kameradan oynatır. Evden uzaktayken ya da **Anlık görüntüler**'i seçtiğinizde Cora Max'iniz kameradan durağan görüntüler alır ve Cora onları birkaç saniyede bir güncellenen, canlıya yakın görüntü olarak gösterir. Cora Max görüntü göndermiyorsa kutucuk bunu söyler.

## Skimmer Gözcüsü {#skimmer-watch}

:::note
Skimmer Gözcüsü kabın nerede olduğunu henüz bilmiyor. **Kabı işaretle**'ye dokunun ve çerçeveyi kabın üstüne sürükleyin.
:::

Skimmer Gözcüsü, skimmer toplama kabını bir kamera aracılığıyla izler ve taşmadan önce sizi uyarır. Kameranın sayfasında, **Skimmer Gözcüsü** kartında yer alır.

![Kabı işaretleme](img/mobile-camera-mark-cup.webp "Çerçeveyi kabın üstüne sürükleyin: alt kenar kabın taban halkasının hemen üstüne, üst kenar ağzın hemen altına.")

1. Kamerayı kaba doğrultun ve **Kabı izle**'yi açın.
2. **Kabı işaretle**'ye dokunun. Çerçeveyi kabın üstüne sürükleyin ve köşelerinden çekerek oturtun: alt kenar kabın taban halkasının hemen üstüne, kap boşken sıvının durduğu yere, üst kenar kabın dolu olduğu yere, ağzın hemen altına. Taban halkasını çerçevenin dışında bırakın: Cora Max onu sıvı seviyesi sanabilir. Daha sonra düğmede **Kabın çerçevesini taşı** yazar.
3. Kabı boşaltın ve **Kap şu an boş**'a dokunun. Cora karşılaştırmak için boş kabın bir görüntüsünü alır. Yaklaşık 10 saniye sürer. Kamerayı ya da çerçeveyi oynatırsanız bunu yeniden yapın.
4. **%… dolulukta uyar** kaydırıcısını sizi uyarması gereken doluluk seviyesine sürükleyin. Biraz pay bırakın, çünkü Cora 15 dakikada bir kontrol eder.

![Bir kamera sayfasında Skimmer Gözcüsü kartı](img/mobile-skimmer-watch.webp "Kap şu an boş, son ölçüm, son 24 saat, Şimdi kontrol et ve kamera ipuçları.")

Cora Max kabı 15 dakikada bir kontrol eder. Kart son ölçümü ve ne kadar önce alındığını gösterir, panonuzdaki kamera kutucuğu da kabın seviyesini gösterir. **Şimdi kontrol et** kabı hemen kontrol eder, bu yaklaşık 10 saniye sürer. **Son 24 saat**, kabın gün boyunca nasıl dolduğunu gösterir.

Grafiğin altında kart, kabın şu anda ne kadar hızlı dolduğunu gösterir, örneğin **Dolma hızı +5,2 %/sa**. Onun altında **Günlük kap sayısı**, son 30 günün çubuk grafiğidir. Günde bir kap, kabın boştan doluya bir kez dolduğu anlamına gelir. Dolu çubuklar tam günlerdir. Gri çubuklar, ölçümlerde boşluk olan veya kabın dolu kaldığı günlerdir, bu yüzden üretim orada olduğundan az görünür. Çerçeveli çubuk bugünün şimdiye kadarki değeridir. Bir günlük ölçüm olana kadar grafik boş kalır.

Her kontrol bir okuma verir ve Cora'nın gösterdiği seviye son beş kontrolün ortadaki değeridir; böylece tek bir tuhaf görüntü seviyeyi oynatmaz. Gerçek bir değişiklik yaklaşık üç kontrolden sonra görünür (30 ila 45 dakika). **Şimdi kontrol et** hemen bir okuma ekler. Kabı işaretledikten ya da **Kap şu an boş**'a dokunduktan sonra sayım baştan başlar. Bir boşaltma ancak kap en az %40 dolu idiyse sayılır. "Kap yok" okumasından sonra geri konan bir kap, ancak günün zirvesinin en az 10 puan altında ve %30'un altında okunuyorsa boşaltılmış sayılır. Normal görüntüler arasındaki tek bir "kap yok" görüntüsü sayımı yeniden başlatmaz, art arda iki tane başlatır. Bozuk bir video karesi hiç görüntü sayılmaz.

Kap **%… dolulukta uyar** seviyenize ulaştığında tek bir bildirim alırsınız. Bildirim yalnızca kap gerçekten o seviyedeyken gelir, yani az önce boşalttığınız bir kap onu tetikleyemez. **Ekipman Arızaları** altında gönderilir, bu yüzden [Bildirimler](/help/mobile-notifications) içinde o kategoriyi açık tutun. Kabı boşalttıktan sonra uyarı yeniden tetiklenmeye hazırdır.

### Skimmer Gözcüsü'nün diğer uyarıları {#skimmer-watch-output}

Skimmer Gözcüsü, skimmer'in kendisi değiştiğinde de haber verir. Bunlar, kap uyarısıyla aynı **Ekipman Arızaları** anahtarını kullanır.

| Bildirim | Ne zaman gelir |
|---|---|
| **Skimmer üretmeyi durdurdu** | Kap dolu değilken 12 saattir yükselmedi (kap boş okunuyorsa 24 saat, çünkü kamera ilk ince katmanı göremez). 3 günlük geçmiş gerekir |
| **Skimmer üretimi düştü** | Art arda iki tam gün, olağan günlük kap sayısının yarısının altında. 7 günlük geçmiş gerekir |
| **Skimmer üretimi arttı** | Bir gün, olağan günlük kap sayısının 2,5 katından fazla. 7 günlük geçmiş gerekir |

Başlık akvaryumun adıyla başlar, mesaj da neye bakacağınızı söyler, örneğin skimmer pompası, su seviyesi ve hava girişi. Kap dolunca bir şeyi kapatmak için [Otomasyonlar](/help/mobile-automation) içindeki **Skimmer kabı dolu** tetikleyicisini kullanın.

### Cora'ya seviyeyi öğretme {#skimmer-watch-teach}

Cora'nın gösterdiği seviye yanlışsa, ona sıvının gerçekte nerede olduğunu gösterin. Cora Max öğrettiğinizi saklar ve o kabın sonraki kontrollerinde kullanır.

- **Seviyeyi ayarla**, kabın ölçülmüş en yeni görüntüsünü yüzde ölçeğiyle açar (kutunun üst kenarında %100, alt kenarında %0). Çizgiyi kaptaki sıvının yüzeyine sürükleyin: üstteki köpüğe veya çeperdeki lekelere değil. **Çizgiyi %1 yukarı** ve **Çizgiyi %1 aşağı** onu küçük adımlarla oynatır. **Kaydet**'e dokunun. Cora Max ardından kabı hemen yeniden kontrol eder (*Kaydedildi. Cora Max kabı şimdi yeniden kontrol ediyor.*). Henüz ölçülmüş görüntü yoksa *Henüz kabın ölçülmüş bir görüntüsü yok. Kabın bir sonraki kontrolünü bekleyin, sonra tekrar deneyin.* yazar. Bu şekilde ayarlanan seviye bir düzeltmedir: zirveyi sizin seviyenizden başlatır ve yükselme, boşaltma ya da süre saymaz.
- **%N doğru mu?** Kart, az önce yaptığı okuma hakkında bunu **Evet** ve **Düzelt** ile sorar; siz ona 3 seviye öğretene kadar, sonra da Cora Max emin olmadığı her seferde. **Evet** o seviyeyi öğretir (*Teşekkürler, Cora Max bundan öğrenir.*), **Düzelt** ise **Seviyeyi ayarla**'yı açar.
- **N seviye öğretildi**, düğmelerin altında, öğrettiğiniz seviyeleri sayar.
- **Emin değil (%N)**, Cora Max'in birincisi kadar olası ikinci bir seviye gördüğü anlamına gelir; bu yüzden değişmek yerine önceki seviyeyi (%N) göstermeyi sürdürebilir. **Seviyeyi ayarla** ile ona doğru seviyeyi öğretin.

Öğretmek isteğe bağlıdır: Skimmer Gözcüsü onsuz da çalışır.

### Ölçüm yanlış görünüyorsa {#skimmer-watch-problems}

| Kartta yazan | Ne yapmalı |
|---|---|
| **Kabın arkasındaki ışık çok parlak** | Kabın arkasındaki ışığı kapatın ya da yerini değiştirin. Aşağıdaki kamera ipuçlarına bakın |
| **Emin değil (düşük güven)** | Görüntü zor okundu. Kamera ipuçlarını kontrol edin, sonra **Şimdi kontrol et**'e dokunun |
| **Emin değil (%N)** | Cora Max neredeyse aynı olasılıkta ikinci bir seviye görüyor. **Seviyeyi ayarla**'ya dokunun ve çizgiyi sıvının yüzeyine sürükleyin. Bkz. [Cora'ya seviyeyi öğretme](#skimmer-watch-teach) |
| **Önce kabı işaretleyin** | **Kabı işaretle**'ye dokunun ve çerçeveyi çizin |
| **Kalibre edilmedi: kabı boşaltın ve Kap şu an boş düğmesine dokunun** | Kabı boşaltın, sonra **Kap şu an boş**'a dokunun |
| **Çerçeve taşındı: yeniden kalibre edin** | Çerçeveyi taşıdınız. Kabı boşaltın ve yeniden **Kap şu an boş**'a dokunun |
| **Cora Max kameradan görüntü alamadı.** | Kameranın açık olduğunu ve akvaryumun Cora Max'inin çevrimiçi olduğunu kontrol edin |
| **Son kontrol başarısız oldu.** | **Şimdi kontrol et**'e dokunun. Başarısız olmaya devam ederse [Sorun giderme](/help/troubleshooting) sayfasına bakın |
| **Henüz ölçüm yok. Cora Max 15 dakikada bir kontrol eder.** | İlk kontrolü bekleyin ya da **Şimdi kontrol et**'e dokunun |

### Kamera ipuçları {#camera-tips}

Karttaki **Kamera ipuçları** size buradakiyle aynı tavsiyeleri verir.

- Kameranın gece görüşünü Otomatik değil Açık (her zaman kızılötesi) yapın, böylece her görüntü gece de gündüz de aynı görünür.
- Kameranın spot ışığını Manuel'e ayarlayın ve kapalı bırakın. Sump'taki kabarcıklar ve su hareket sayılır ve ışığı sürekli yakar.
- Güçlü ışıkların kabın arkasından doğrudan kameraya parlamasını önleyin.

### Cora Max'te {#skimmer-watch-on-cora-max}

![Cora Max'te kamera kutucukları, biri skimmer kabının seviyesini gösteriyor](img/max-skimmer-watch.webp "Cora Max'te kamera kutucuğu kabın seviyesini ve ne kadar eski olduğunu gösterir.")

Cora Max'te kamera kutucuğu ve tam ekran kamera, doluluk seviyesi ve ölçümün ne kadar eski olduğuyla birlikte **Kap** gösterir. Çip, kap uyarı seviyenize 10 puan kaldığında turuncuya, ona ulaştığında kırmızıya döner. Tam ekran kamerada **%… olunca uyar** düğmesi, seviyeyi orada da değiştirebileceğiniz **Köpük kabı uyarısı**'nı açar. Bir kontrol çalışırken canlı görüntü birkaç saniye duraklayabilir. Ayrıntılar [Cora Max'ten ekipman kontrolü](/help/max-device-control) sayfasında.

Çip, kabın dolmasına kaç saat kaldığını da gösterir, örneğin *Kap %36 · 5 dk önce · ~6 sa içinde dolu*. Bu, kabın %100'e ulaşmasına kalan, yuvarlanmış saat sayısıdır ve hiçbir zaman 1 saatten az olmaz. Her ölçümde son 2 saatlik dolmaya göre yeniden hesaplanır. Kap dolmuyorsa, tepeye yakınsa (%95 ve üzeri) ya da ölçüm eskiyse gizlenir. Küçük kamera kutucuğunda üçüncü satırdır: **~6 sa içinde dolu**. Cora Mobile aynı çipi kameranın görüntüsünde ve pano kutucuğunda gösterir ve saatleri yalnızca satırın tamamı sığdığı yerde ekler.

## Görüntülere ne olur {#pictures}

Evde video doğrudan kameradan oynar ve kaydedilmez. Evden uzaktayken kamera başına yalnızca bir durağan görüntü saklanır ve her yenisi bir öncekinin yerine geçer. Skimmer Gözcüsü, işaretlenen kabın en son görüntüsünü, son 24 saatin doluluk ölçümlerini (yalnızca sayılar) ve boş kabın küçük bir görüntüsünü saklar. Bunlar kamerayı kaldırdığınızda ya da hesabınızı sildiğinizde silinir. Tüm ayrıntılar [gizlilik politikasında](/privacy-policy.html).
