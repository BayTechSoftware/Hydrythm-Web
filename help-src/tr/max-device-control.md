---
title: Cora Max'ten ekipman kontrolü
description: Cora Max'te Neptune Apex, Trident ve DŌS, Red Sea ReefBeat, Jecod ve AquaWiz için cihaz sayfaları, markaya göre.
section: Cora Max
reviewed: 2026-12-22
order: 6
group: Equipment
twin: mobile-device-control
---

Bu sayfa, Cora Max'te her cihazın sayfasında neleri görüp yapabileceğinizi marka marka anlatır. Cora Max telefonunuzla aynı ekipmana ulaşır. Bir cihaz sayfasını üst çubuktaki cihazlar simgesinden, **Ayarlar → Cihazlar** yolundan ya da panoda bir cihaz kutucuğuna dokunarak açın.

![Cora Max'te besleme düğmeleri ve prizleriyle bir Apex sayfası](img/max-device-control.webp "Besleme A–D ve İptal, ardından bir duvar ekranı için yerleştirilmiş prizler.")

:::warning Bu kontroller canlı ekipman üzerinde çalışır
Önizleme ve geri alma yoktur. Dokunduğunuz anda bir komut gider, ama göndermek yapıldığı anlamına gelmez. Sonuç **Onaylandı**, **Onaylanmadı**, **Reddedildi** ya da **Değişiklik yok** olarak döner ve hangisi olduğunu [Etkinlik günlüğü](/help/max-activity) içinde görebilirsiniz.
:::

Ekipmanı Cora Max'te (**Ayarlar → Cihazlar** içindeki **Cihaz ekle**) veya telefonunuzda eklersiniz. Başka bir akvaryuma taşımak ve kaldırmak telefonunuzda yapılır. Hesabınızda olduğunda Cora Max onu gösterir. [Cihaz ekleme ve kaldırma](/help/max-devices#adding-and-removing-devices) ve [Ekipmanınızı bağlama](/help/mobile-connections) sayfalarına bakın.

## Neyin sayfası var {#what-has-a-page}

| Cihaz | Ne gösterir |
|---|---|
| **Neptune Apex** | Problar ve prizler, her prizi açıp kapatabilirsiniz |
| **Trident** | Test durumu, reaktif ve atık seviyeleri ve bir test başlatma düğmesi |
| DŌS QD dahil **DŌS** | Her kafanın dozajı, zamanlaması, ne kadar yeteceği ve kap hacmi (duraklatma, doldurma, şimdi dozajlama ve tek seferlik yirmi saniyelik bir ölçümle) |
| **Red Sea ReefBeat** | Ünitede ne varsa: dozaj kafaları, depo, rulo günleri, pompa modu |
| **Jecod** | Pompa modu ve yoğunluğu ve günlük programı |
| **AquaWiz** | Ölçümleri ve pompası, **Şimdi oku** ve **pH'ını da oku** anahtarı |

Çoğu cihaz sayfasının sağ üstünde **Yeniden adlandır**, **Uyarılar**, **Ayarlar**, **Başka bir akvaryuma taşı** ve **Kaldır** içeren bir üç nokta menüsü bulunur; yalnızca cihazın desteklediği seçenekler gösterilir. Apex sayfasında bu menü yoktur. Işıklarda **Yeniden adlandır**'dan önce bir ışık ya da grup seçin. Yeni ad telefonunuzda da görünür. Ayrıntılar [Cihazlar ve cihaz sağlığı](/help/max-devices) sayfasında.

## İnternet kesildiğinde {#internet-down}

Bu Cora Max bazı ekipmanları doğrudan ev ağınız üzerinden açıp kapatır, örneğin akvaryumun başındaki Cora Max'te Neptune Apex prizlerinizi. Orada bir dokunuş internetiniz kesikken de çalışabilir. Telefonunuzdan gelen komutlar, sahneler, otomasyonlar ve ikinci bir Cora Max'ten gelen komutlar Cora Cloud üzerinden geçer, bu yüzden internet gerektirir.

## Şu an çalışıyor {#running-now}

Bir şey çalışırken üst çubukta **Şu an çalışıyor** rozeti görünür: bir besleme modu, süreli bir sahne, bir dozlama, bir güncelleme indirmesi ya da bir kalibrasyon. Dokunursanız, çalışan her iş için bir satır ve onun saati olan bir kart açılır. Cora o tür işi durdurabiliyorsa satırda **Durdur** düğmesi, ayrıca cihazın sayfasını açan bir düğme bulunur. **Durdur**'a dokunduktan sonra düğme **Durduruldu** olur, cihaz onaylamadıysa turuncu **Onaylanmadı** olur. Cora dışında başlattığınız bir besleme görünmez.

## Neptune Apex {#neptune-apex}

Apex sayfası problarınızı ve prizlerinizi, en üstte de besleme döngülerinizi listeler. Her priz **Otomatik**, **Kapalı** ve **Açık** arasında geçer, asma kilitli prizler onay ister. Üç durumun ve besleme modunun nasıl çalıştığı [Prizler ve kontroller](/help/max-controls) sayfasında.

Prizlere panonun altından yukarı kaydırarak açtığınız **Besleme ve prizler** panelinden de ulaşabilirsiniz. Bu pano için açılmış prizleri (hiç seçmediyseniz hepsini) listeler.

Birkaç modülü olan büyük bir Apex tüm prizlerini ve problarını gösterir. DŌS kafaları priz listesinde hiçbir zaman görünmez, böylece orada birini açıp çalışır halde bırakamazsınız. Kafanın kendi sayfasından dozaj yapın.

Bir prizin sayfasında ayrıca **30 dk kapat** vardır. Prizi hemen kapatır ve süre dolunca Cora onu yeniden açar. **Daha kısa** ve **Daha uzun** ile 1, 5, 10, 15, 20, 30, 45, 60, 90 ya da 120 dakika seçin. Cora *Kapalı. Cora 30 dk sonra yeniden açacak.* der. Zamanlayıcıyı kuramadıysa ya da prizi yeniden açacak çevrimiçi bir Cora Max yoksa bunu söyler ve prizi kendiniz açarsınız. Priz zaten kapalıysa düğme sunulmaz ve prize sonradan gelen her komut zamanlayıcıyı iptal eder.

Akvaryumunuzun adresinde başka bir seri numaralı farklı bir Neptune Apex yanıt verirse Cora Max **Burada başka bir Neptune Apex yanıt veriyor** yazan bir kart gösterir. Apex'inizi değiştirdiyseniz ya da sıfırladıysanız **Bu benim yeni Neptune Apex cihazım**'a, sonra **Bu Neptune Apex kullanılsın mı?** penceresinde **Kullan**'a dokunun: *Cora bir sonraki okumadan itibaren yeni Neptune Apex cihazını kullanacak.* Aksi halde **Aramaya devam et**'e dokunun.

### Trident {#trident}

Trident sayfası test durumunu ve reaktif ve atık seviyelerini gösterir. Buradan bir test başlatabilir ve sayfanın üç nokta menüsündeki **Uyarılar** ile bir dolum uyarısı kurabilirsiniz.

## DŌS kafaları {#dos-heads}

Cora'nın bir DŌS kafasıyla elle dozaj yapabilmesi için onu bir kez ölçmeniz gerekir. **Dozajlamak için ölç**, kafayı bir ölçü kabına yirmi saniye çalıştırır ve siz ne kadar çıktığını girersiniz. Cora kafa başına tek bir ölçüm tutar ve hangi Cora Max almış olursa olsun en yenisini kullanır. Kafanın sayfası nerede ve ne zaman ölçüldüğünü gösterir.

Elle bir dozdan sonra, Apex Fusion'da Kapalı'ya ayarladığınız bir kafa Kapalı kalır. Diğer her kafa Otomatik'e döner.

Bir DŌS'un seviye sensörü yoktur ve boş bir kaptan dozaj yapmaya devam eder. DŌS sayfasının üç nokta menüsündeki **Uyarılar** ile bir dolum uyarısı kurun. Ayrıntılar [Dozaj pompası uyarıları](/help/mobile-device-control#doser-alerts) bölümünde.

DŌS sayfasının üstündeki **Tüketim** düğmesi, tüm DŌS için tek bir anahtar olan **Tüketim için dozaj pompasını kullan** ayarını ve her kafanın **Şu olarak sayılır** ürününü telefonunuzdaki gibi açar. Bkz. [Tüketim](/help/mobile-dosing#consumption).

### Bir kafa hâlâ dozluyor olabilirse {#dos-held-head}

Elle yapılan bir dozlamadan sonra Cora Max kafayı durdurur ve durduğunu kontrol eder. Bunu doğrulayamazsa kırmızı bir uyarı bunu söyler: *Cora, İyot kafasının manuel dozlamadan sonra durduğunu doğrulayamadı; hâlâ dozluyor olabilir. Apex Fusion'ı hemen açın ve kafayı yeniden Auto konumuna alın. Cora onu durdurmayı denemeye devam ediyor.* Ayrıca bir kez kritik bir bildirim gelir, *İyot: hâlâ dozluyor olabilir*, telefonunuz da aynı uyarıyı gösterir. Apex Fusion'ı açın ve kafayı yeniden Auto konumuna alın. Artık Manual On konumunda değilse, uyarıdaki düğmeyle uyarıyı temizleyin ve **İyot için uyarı silinsin mi?** sorusunu onaylayın. Cora o zaman denemeyi bırakır ve Apex'e hiçbir şey gönderilmez.

### Bir kafanın ne için kullanıldığı {#what-a-head-is-used-for}

Bir kafanın ayarlar sayfasında (üç nokta menüsündeki **Ayarlar**) **Kullanım amacı**'nı ayarlayabilirsiniz. Seçenekler **Takviye**, **Su değişimi: yeni tuzlu su girişi**, **Su değişimi: eski su çıkışı**, **Kalkwasser**, **Kalsiyum reaktörü**, **Yem** ya da **Su tamamlama** ve **Diğer**'dir. Kullanım amacı iki şeyi değiştirir.

- Ne kadar büyük bir kabı izleyebileceği. Her kullanım amacı 1.000 litreye kadar bir kabı izleyebilir. Apex'in kendi 150 litrelik sayacının üstünde hacmi Cora kendisi izler ve Apex sayacını her 100 litrede bir sıfırlar.
- Elle büyük bir doz alıp alamayacağı. Takviye ve Yem kafaları bugünkü küçük, dikkatli sınırı korur. Diğer her kullanım amacının 10 litrelik kesin bir tavana kadar kendi **Elle verilecek en büyük dozaj** sınırı ve kendi **Otomasyonlar ve Asistan için günlük sınır** değeri olabilir.

Bir su değişimi çiftini (yeni tuzlu su girişi, eski su çıkışı) **Eşleştirilmiş kafa** olarak bağlayabilir ve bir **Denge uyarısı üstünde** miktarı ayarlayabilirsiniz. İki kafanın gün içindeki toplamları bundan fazla açılırsa Cora sizi uyarır. Dengesiz bir çift genellikle bir tarafın olması gerektiği gibi pompalamadığı anlamına gelir.


## Red Sea ReefBeat {#red-sea}

Her Red Sea ünitesinin yaptığı işe uyan bir sayfası vardır: ReefDose kafaları ve kapları, ReefATO+ deposu, ReefMat rulo günleri ve ReefRun pompa hızları. ReefDose kafaları, ReefATO+ deposu ve ReefMat rulosu için sarf malzemesi uyarıları ünite sayfasının üç nokta menüsündeki **Uyarılar** ile kurulur. Bir ReefDose sayfasında **Dozaj** düğmesi **Dozaj kuyruğu** seçeneklerini içerir.

Bir ReefDose sayfasında **Tüketim için dozaj pompasını kullan** ve her kafanın **Şu olarak sayılır** ürünü telefonunuzdaki gibi burada da ayarlanabilir. Cora Max yerleşik ürünleri listeler; telefonunuzda oluşturulan özel bir ürün **Özel ürün** olarak görünür. Bkz. [Tüketim](/help/mobile-dosing#consumption).

Bir Red Sea ünitesi kendini durdurursa sayfası neyin yanlış olduğunu söyler ve çözümü hemen yanına koyar. Bu **Sürdür**, **Acil durumu temizle**, **Sensör temizlendi**, **Zaten yeni bir rulo yükledim** ya da bir dozaj kafası için **Sıfırla**'dır.

### En yüksek günlük doz {#reefdose-max-daily}

Her kafanın başlangıçta günde 300 mL olan bir **En yüksek günlük doz** değeri vardır. Otomasyonların, Asistan'ın, sesin ve sizin ayarladığınız günlük dozun bir günde en çok ne kadar dozlayabileceğini sınırlar. **En yüksek günlük doz** kutucuğuna dokunun, günlük mL değerini girin (0'dan büyük, en çok 10.000) ve kaydedin ya da **Varsayılanı kullan**'a dokunun. Sınırın üstünde Cora *40 mL, bu kafanın 30 mL'lik en yüksek günlük dozunun üzerinde. Önce bu kafanın ayarlarından en yüksek günlük dozu yükselt.* der. Bir Neptune DŌS'un, başlangıçta 10 mL olan kendi **Otomasyonlar ve Asistan için günlük sınır** değeri vardır.

### Süreli dolum {#reefato-timed}

**Su tamamlamayı başlat** ve **Su tamamlamayı durdur** düğmelerinin yanında süreli bir su tamamlama vardır. 1 ile 60 saniye arasında bir değer seçin (başlangıçta 10) ve **10 saniye doldur**'a dokunun. Cora **Süreli dolum başlatılsın mı?** diye sorar: *RO/DI suyu 10 saniye boyunca tanka akar, sonra Cora Max pompayı durdurur.* Sonra *10 saniye dolduruluyor. Süre dolunca Cora Max pompayı durdurur.* der. Süreli dolum her zaman akvaryumun Cora Max'i üzerinden internetle çalışır, bu yüzden çevrimiçi bir tane olmalıdır. Yoksa Cora *Süreli dolum internet üzerinden çalışır ve Cora ona ulaşamadı. Hiçbir şey başlatılmadı.* der. Biri çalışırken ikincisi *Bu ReefATO+ üzerinde zaten süreli bir dolum çalışıyor. Yeni bir şey başlatılmadı.* der. Etkinlik günlüğünde **Süreli dolum** görünür.

Sayfa ayrıca cihazın bildirdiği her ölçümü listeler ve her biri bir kuralda kullanılabilir. Ham sızıntı değeri **ATO sızıntı sensörü ham değeri** olarak adlandırılır ve sızıntı sensörü sayılmaz.



## Jecod {#jecod}

Jecod sayfası pompanın modunu ve yoğunluğunu gösterir ve ikisini de değiştirebilirsiniz. Cora Max'teki her dalga pompası sayfası (Jecod) aynı düzene sahiptir: pompanın durumu başlık satırında, adının yanında, ardından güç anahtarı ve **Besleme** bulunan üst çubuk, ardından iki kart, **Manuel** ve **Zamanlama**.

Bir Jecod pompasında üst çubukta güç anahtarı, şu an çalışan desen ve dört etiketli **Besleme** bulunur: **5**, **10**, **15** ve **30** dk. Pompayı o kadar duraklatmak için bir etikete dokunun. Çubuğun altında bu iki kart vardır:

- **Manuel**: bir ayara dokunarak tüm gün çalıştırın.
- **Zamanlama**: gün grafiği ve plan listesi; geçerli planda **şimdi** yazar. **Düzenle** düzenleyiciyi açar, ⋮ menüsünde **Zamanlamayı şuraya kopyala…**, **Zamanlamayı farklı kaydet…**, **Kayıtlı zamanlamalar…** ve **Şuradan kopyala…** bulunur.

Çalışan kartın bir çerçevesi ve **Çalışıyor** etiketi vardır. Jecod pompasında **Beslemeyi bitir** düğmesi yoktur. Besleme için duraklayabilen her Jecod pompası **5**, **10**, **15** ve **30** dk düğmelerini gösterir. Bir Jecod Pro pompasında dalga desenlerindeki Besleme kutucuğu aynı işi 10 dakika için yapar. Akvaryumdan uzaktaki bir Cora Max üzerinden ulaşılan Jecod pompası yalnızca 10 dakika besler. Şu anda besleyemeyen bir pompa nedenini düğmelerin altında kısa bir satırda gösterir, uzun basınca tam cümleyi görürsünüz. Telefondan başlatılan bir beslemeyi Cora Max de bitirir: süre dolunca pompa programına döner.

Jecod pompası günlük zamanlamalarını telefonunuzda olduğu gibi duvardaki ekranda da yazabilirsiniz. Düzenleyici aynıdır: bir gün grafiği, bir periyot listesi ve bir eylem satırı. Zamanlama kartındaki planlar yalnızca okumak içindir: zamanlamadaki her değişiklik düzenleyiciden geçer ve orada **Pompaya kaydet**'e dokunana kadar hiçbir şey gönderilmez. **Kayıtlı zamanlamalar…** ya da **Şuradan kopyala…** içinde seçilen bir zamanlama da aynı şekilde düzenleyicide açılır. Düzenleyiciyi kaydedilmemiş değişikliklerle kapatırsanız önce sorar. Ayrıntılar [Ekipman zamanlamaları](/help/mobile-schedules) sayfasında.

### Bir zamanlamayı kopyalama {#copying-a-schedule}

**Şuradan kopyala…**, bu Cora Max'in hizmet verdiği herhangi bir akvaryumdaki başka bir dalga pompasının zamanlamasını alır. Her plan bu pompanın sahip olduğu en yakın modu alır, hızlar pompanın çalıştırabileceği sınırlarda tutulur ve **Bu pompada ne değişir** her değişikliği listeler. **Düzenleyiciye yükle** kopyayı bu pompanın düzenleyicisine koyar. Orada **Pompaya kaydet**'e dokunana kadar hiçbir şey gönderilmez. Zamanlamasını Cora'nın henüz okumadığı bir pompa, nedeniyle birlikte soluk görünür.

**Zamanlamayı şuraya kopyala…** bu günü bu Cora Max'in hizmet verdiği her akvaryumdaki diğer pompalara verir; her pompa *Akvaryum · Pompa* olarak listelenir. Pompaları işaretleyin ve **İncele**'ye dokunun. Henüz hiçbir şey gönderilmez. **Kopyaları incele** her pompayı durumuyla (**Kaydedilmedi**, **Pompaya kaydedildi** ya da nedeniyle birlikte **Başarısız**) ve kaç değişiklik alacağıyla listeler. **Düzenleyiciyi aç** o pompanın kendi düzenleyicisini kopyalanan günle açar ve günü yalnızca o düzenleyicideki kaydetme gönderir, yalnızca o pompaya. Bir kaydetme başarısız olursa taslak saklanır, böylece yeniden deneyebilirsiniz. Bazı pompalar kaydedilmemişken çıkarsanız Cora önce sorar: *Kaydedilmemiş kopyalar silinsin mi?*

### Başka bir pompanın tersine çalıştırma {#jecod-anti-sync}

Program düzenleyicide **Ters senkron al**, aynı akvaryumdaki başka bir Jecod pompasının gününü bu pompanın düzenleyicisine, çalışan her hız ters çevrilmiş olarak yükler: oradaki %30 burada %70 olur. Durma ve besleme dönemleri olduğu gibi kalır. Diğer pompayı **Hangi pompanın tersine çalışsın?** penceresinde seçin. **Pompaya kaydet**'e dokunana kadar bu pompaya hiçbir şey gönderilmez. Akvaryumdaki başka hiçbir Jecod pompasının programı yoksa Cora *Bu tanktaki başka hiçbir Jecod pompasının tersine çalışılacak bir programı yok.* der.


## AquaWiz {#aquawiz}

Bir AquaWiz KH Controller'ın Cora Max'te kendi sayfası vardır. Onu **Cihazlar** içindeki satırından açın. **Şimdi oku**, kontrolörden yeni bir okuma ister, kontrolör başına en çok 15 dakikada bir. Cora *Güncellendi*, ya da *Yakın zamanda güncellendi, sonraki yenileme 14:20 saatinde*, ya da *AquaWiz'e ulaşılamadı. Birazdan tekrar deneyin.* der. **pH'ını da oku** anahtarı kontrolörün pH probunu diğer pH kaynaklarınızın yanına ekler. Adını **Cihazlar** içindeki satırından değiştirebilirsiniz. **Cihaz ekle → AquaWiz** ile ya da telefonda ekleyin. Bkz. [Ekipmanınızı bağlama](/help/mobile-connections). Bir kural ya da sahne de onu **AquaWiz'i şimdi oku** adımıyla okuyabilir.

### Cora Max'ten saatlik okuma {#aquawiz-hourly}

AquaWiz, Cora'nın bulutunu yalnızca 12 saatte bir okumasına izin verir. Alkaliniteyi güncel tutmak için akvaryumun ana Cora Max'i kontrolörü doğrudan da okur, saat başından on dakika önce, saatte bir kez:

- Birkaç saniyeliğine kontrolörün kendi Wi-Fi ağına bağlanır, son sonucu okur ve hemen ev Wi-Fi'nize döner. Bu sırada Cora Max yaklaşık 4 saniye çevrimdışı kalır.
- Ev Wi-Fi şifreniz bu işlem için hiçbir yere kaydedilmez veya gönderilmez.
- Bunu yalnızca akvaryumun ana Cora Max'i yapar. Aynı akvaryumdaki ikinci bir Cora Max yapmaz.
- Cora Max meşgulken (sizinle konuşurken, güncellenirken, eşleşirken ya da Wi-Fi değiştirirken) bekler ve o saatin sonuna kadar bir iki dakikada bir yeniden dener. Sonra bir sonraki saati bekler.
- Kontrolör Cora Max'in Wi-Fi menzilinde olmalı ve ürün yazılımı yerel erişim sunmalıdır. Üst üste iki okuma başarısız olursa Cora Max günün geri kalanında denemeyi bırakır ve 12 saatlik bulut okuması devam eder.

Cora Max'ten gelen bir ölçüm, telefondaki AquaWiz kartında **Cora Max cihazınızdan saatlik** olarak görünür. Ayrıca [Uyarılar](/help/mobile-alerts#equipment-faults) sayfasında anlatılan su kutusu seviyesi uyarılarını da getirir. Pompa ve pH probu uyarıları için Cora Max gerekmez.


## Bluetooth çalışmayı durdurursa {#bluetooth-stopped}

Cora Max ışıkları, pompaları ve sensörleri Bluetooth üzerinden okur. Bluetooth'u durursa ve yalnızca yeniden başlatma onu geri getiriyorsa, ekranın üzerinde bir kart belirir: **Bluetooth çalışmayı durdurdu**, **Şimdi yeniden başlat** ve **Sonra** ile. Adımlar [Cora Max "Bluetooth çalışmayı durdurdu" diyor](/help/troubleshooting#bluetooth-stopped-working) bölümünde.

## Sarf malzemeleri {#consumables}

Dolum eşiklerini (reaktif, kaplar, depolar) burada da telefonunuzdaki gibi cihazın kendi sayfasında ayarlarsınız. Ayrıntılar [Sarf malzemeleri](/help/mobile-consumables) sayfasında.

## Akvaryumun başında kaydetme ve hesaplama {#logging-and-calculating-at-the-tank}

İki şey duvardaki ekranda çoğu zaman telefondan daha kolaydır.

- **Parametreleri kaydet**, test sonuçlarını ekran klavyesiyle yazmanızı sağlar. Akvaryum menüsündedir.
- **Dozaj hesaplayıcı**, akvaryumun hacminden ve ürün yoğunluklarınızdan bir düzeltme dozu hesaplar. Onu bir parametrenin sayfasından açın. Telefonunuzla aynı hacmi ve ürün yoğunluklarını kullanır, bu yüzden burada hesaplanan bir doz orada hesaplananla aynıdır. Ayrıntılar [Dozaj](/help/mobile-dosing) sayfasında.

## İkinci bir Cora Max'te {#on-a-second-cora-max}

Bir akvaryumu birden fazla Cora Max gösterdiğinde, o akvaryumun ekipmanını bunlardan biri okur. Cihaz sayfaları ona akvaryumdaki Cora Max der. Diğerleri cihaz sayfalarını yine açabilir ve **Bulut** yazan bir durum etiketi bunlardan birinde olduğunuz anlamına gelir. Akvaryumdaki Cora Max'in en son ne okuduğunu ve ne kadar önce okuduğunu gösterirler. Her komut Cora Cloud üzerinden akvaryumdaki Cora Max'e gider ve onu o yerine getirir.

Birkaç şey yalnızca akvaryumdaki Cora Max'te çalışır.

- **Dozajlamak için ölç** ve **Yeniden ölç** yalnızca orada görünür. Bir kafa ölçüldükten sonra **Şimdi dozajla** her Cora Max'ten çalışır.
- Bir Jecod zamanlamasını başka bir Cora Max'ten ancak akvaryumdaki Cora Max pompayı son bir saat içinde okuduysa değiştirebilirsiniz ve yalnızca Bluetooth üzerinden konuşan bir pompa için asla değiştiremezsiniz. Oradan tek bir **Pompaya kaydet** en fazla 12 değişiklik gönderir, bu yüzden daha büyük bir düzenlemeyi parçalar halinde gönderin.

## Neyin, neyle değiştirildiği {#what-was-changed-and-by-what}

Her eylem, ona neyin neden olduğuyla birlikte kaydedilir. Ayrıntılar [Cora Max'te Etkinlik günlüğü](/help/max-activity) sayfasında.
