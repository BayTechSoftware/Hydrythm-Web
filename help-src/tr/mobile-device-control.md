---
title: Ekipmanınızı kontrol etme
description: Canlı durumunu görmek ve prizleri, pompaları, dozaj kafalarını ve test cihazlarını marka marka değiştirmek için bir cihazın sayfasını açın.
section: Cora Mobile
reviewed: 2026-12-27
order: 13
group: Equipment
twin: max-device-control
---

Canlı durumunu görmek ve yaptığı şeyi değiştirmek için bir cihazın kendi sayfasını kullanın. Onu **Cihazlar** sekmesinde cihaza dokunarak ya da panodaki kutucuğuna dokunarak açın.

![Cora Mobile'da bir ReefATO+ sayfası](img/mobile-device-detail.webp "Durum, bugünün ölçümleri ve su seviyesi, ardından sızıntı, dolumlar ve pompa.")

Her cihaz sayfası aynı şekilde düzenlenmiştir. Ad ve ayrıntılar en üstte, ardından bir sıra canlı ölçüm, cihazın bildirdiği her durum ve kontrolleri gelir. Sağ üstteki üç nokta menüsünde **Yeniden adlandır**, **Uyarılar**, **Ayarlar** ve **Cihazı kaldır** bulunur; yalnızca cihazın desteklediği seçenekler gösterilir. **Uyarılar**, [Sarf malzemeleri](/help/mobile-consumables) sayfasında anlatıldığı gibi o cihazın uyarı eşiklerini ayarlar. Ait olduğu akvaryum ve bağlantısı **Ayarlar** altındadır. Bir cihazı ilk başta nasıl ekleyeceğiniz [Ekipmanınızı bağlama](/help/mobile-connections) sayfasında.

Ekipmanınıza atlayın: [Neptune Apex](#neptune-apex) · [Trident](#trident) · [DŌS](#dos) · [Red Sea](#red-sea) · [ReefDose](#reefdose) · [ReefRun](#reefrun) · [ReefMat](#reefmat) · [ReefATO+](#reefato) · [Dozaj pompası uyarıları](#doser-alerts) · [Jecod](#jecod) · [AquaWiz](#aquawiz)

:::warning Bu kontroller canlı ekipman üzerinde çalışır
Önizleme ve geri alma yoktur. Bazı kontroller önce onay ister.
:::

## Bir komut gönderdiğinizde ne olur {#what-happens-when-you-send-a-command}

Bir komut her zaman ulaşmaz. Cora size dört şeyden hangisinin olduğunu söyler:

| Sonuç | Anlamı |
|---|---|
| **Onaylandı** | Ekipman değişikliği kabul etti ve yeni durumunu bildirdi |
| **Onaylanmadı** | Komut gitti ama yanıt gelmedi. **Bu "bilmiyoruz" demektir. Çalıştığı anlamına gelmez.** Cihazın kendi durumunu kontrol edin |
| **Reddedildi** | Bir şey onu geri çevirdi (bir güvenlik kuralı, bir kilit ya da ekipmanın kendisi) ya da hiçbir Cora cihazı onu zamanında almadı. İptal edildi ve hiçbir şey çalışmadı |
| **Değişiklik yok** | Ekipman zaten istediğiniz şekilde ayarlıydı |

Her sonuç, ona neyin neden olduğuyla birlikte [Etkinlik günlüğü](/help/mobile-activity) içine kaydedilir.

Akvaryumda Cora Max yokken Neptune Apex, Red Sea ve Jecod ekipmanı yalnızca yerel çalışır: bir komut göndermek için telefonunuzun aynı ağda (ya da Bluetooth menzilinde) olması gerekir. Akvaryumda bir Cora Max varken Cora Mobile, siz evden uzaktayken bile komutu o Cora Max üzerinden gönderir.

## Şu an çalışıyor {#running-now}

Bir şey çalışırken panonun üst kısmında **Şu an çalışıyor** rozeti görünür: bir besleme modu, süreli bir sahne ya da bir dozlama. Dokunursanız, çalışan her iş için bir satır ve onun saati olan bir sayfa açılır. Cora o tür işi durdurabiliyorsa satırda **Durdur** düğmesi bulunur. Dokunduktan sonra düğme **Durduruldu** olur, cihaz onaylamadıysa turuncu **Onaylanmadı** olur. Cora dışında başlattığınız bir besleme için rozet görünmez.

## Neptune Apex {#neptune-apex}

![Cora Mobile'da durumunu, Trident modüllerini ve Parametre Eşlemesi'ni gösteren bir Apex sayfası](img/mobile-apex.webp "Apex sayfası: Durum, Modüller ve Parametre Eşlemesi.")

Apex sayfası kontrolörün durumunu, ardından **Modüller** ve **Parametre Eşlemesi**'ni gösterir. Üç nokta menüsünde **Yeniden adlandır**, **Ayarlar** ve **Cihazı kaldır** bulunur.

- **Modüller**, takılı her Trident ve DŌS'u listeler. Kendi sayfasını açmak için birine dokunun.
- **Parametre Eşlemesi**, her probun neyi besleyeceğini seçtiğiniz yerdir. Problar Cora'ya kaynak olarak bildirir ve onları bir panoya koyabilirsiniz. [Parametre Eşlemesi ve problar](/help/mobile-probes) sayfasına bakın.
- Menüdeki **Ayarlar** altında bulunan **Akvaryumlar**, Apex'in hangi akvaryumlara hizmet ettiğini gösterir. Düzenlemek için **Değiştir**'e dokunun.
- **Prizler**, panodaki bir **Priz** widget'ından **Otomatik**, **Kapalı** ve **Açık** arasında geçer. Otomatik, kontrolü Apex programınıza geri verir. [Widget rehberi](/help/mobile-widgets#outlet) sayfasına bakın.
- **N dk kapalı.** Bir prizin sayfasında **30 dk kapat**, prizi hemen kapatır ve süre dolunca Cora onu yeniden açar. **Daha kısa** ve **Daha uzun** ile 1, 5, 10, 15, 20, 30, 45, 60, 90 ya da 120 dakika seçin. Cora *Kapalı. Cora 30 dk sonra yeniden açacak.* der. Zamanlayıcıyı kuramadıysa ya da prizi yeniden açacak çevrimiçi bir Cora Max yoksa bunu söyler ve prizi kendiniz açarsınız. Priz zaten kapalıysa düğme sunulmaz ve prize sonradan gelen her komut zamanlayıcıyı iptal eder.

Apex'iniz kendi programını çalıştırmaya devam eder. Cora bir prizi yalnızca siz istediğinizde değiştirir.

## Trident {#trident}

Trident sayfası mevcut test durumunu ve reaktif ve atık su seviyelerini gösterir. Buradan bir test başlatabilirsiniz.

Ayrıca kalan testler ve atık şişesi için bir uyarı kurabilirsiniz, böylece Cora reaktif bitmeden ya da şişe dolmadan önce sizi uyarır. [Sarf malzemeleri](/help/mobile-consumables) sayfasına bakın.

## DŌS {#dos}

![AquaBus'ta yanıt vermeyen bir DŌS'u, son kalan süresi, bugünkü dozu ve günlük planıyla gösteren bir DŌS sayfası](img/mobile-dos.webp "AquaBus'tan düşmüş bir DŌS: sayfa son bilinen değerlerini ve bir Dikkat gerekiyor kartını gösterir.")

Bir DŌS QD tam olarak bir DŌS gibi çalışır ve buradaki her şey ikisi için de geçerlidir. Bir Cora Max Apex'inizi okuduğunda dozaj kafaları DŌS sayfasında görünür. Priz listesinde hiçbir zaman görünmezler.

Her dozaj kafası neyi dozladığını, zamanlamasını, bugün ne dozladığını ve kapta ne kadar kaldığını gösterir. Ayrıca bunun mevcut hızla kaç gün yeteceğini gösteren **Kalan süre**'yi de gösterir.

DŌS, AquaBus'ta yanıt vermeyi bırakırsa sayfası **Veri yolunda değil** ve bir **Dikkat gerekiyor** kartı gösterir. Bu durumda sayfadaki değerler şu anda yaptığı şey değil, bildirdiği son değerlerdir. Modülün AquaBus kablosunu ve Apex'i kontrol edin.

Her kafa için şunları yapabilirsiniz:

- Zamanlamasını **Duraklat** ve **Sürdür**
- **Doldur**: Cora'ya kabın yeniden dolu olduğunu söylemek ya da içinde ne kadar olduğunu ayarlamak için (**Toplam Hacim** kabın boyutu, **Kalan Hacim** şu anda içinde olan miktardır, **Dolu** birini diğerine eşitler)
- **Şimdi dozajla**: elle ölçülü bir doz için

:::note Zamanlamaları Apex Fusion'da düzenleyin
Cora zamanlamayı gösterir ve neyin dozlandığını izler, ama zamanlamayı değiştirmez. Zamanlamayı, dozaj hızını ve doz sayısını Apex Fusion uygulamasında düzenlersiniz. Duraklatma, doldurma ve elle dozaj burada çalışır.
:::

:::note Elle dozaj yapmadan önce bir kafayı ölçün
Cora, kafa ölçülene kadar elle dozaj yapmaz. **Dozajlamak için ölç** ve **Yeniden ölç**, akvaryum için dozaj yapan Cora Max'tedir. Cora kafayı yirmi saniye çalıştırır, siz çıkan miktarı ölçersiniz, Cora da kafanın gerçek hızını hesaplar. Tek bir ölçüm her Cora Max ve Cora Mobile için geçerlidir. Her kafayı bir kez ve hortumunu değiştirdikten sonra yeniden ölçün.
:::

:::warning Bir DŌS kabı boşken de dozaj yapmaya devam eder
Ünitenin seviye sensörü yoktur ve kendi kendine durmaz. Cora'nın kap boşalmadan önce sizi uyarması için DŌS sayfasının üç nokta menüsündeki **Uyarılar** altında her kafa için bir dolum uyarısı kurun. [Dozaj pompası uyarıları](#doser-alerts) bölümüne bakın.
:::

Bir DŌS sayfasındaki **Tüketim** kartı ReefDose'unkiyle aynı çalışır: **Tüketim için dozaj pompasını kullan** tüm DŌS için tek bir anahtardır ve her kafanın kendi **Şu olarak sayılır** ürünü vardır. Reef Buddy, kafanın bugün şimdiye kadar dozladığını değil, kafa için programlanan günlük hacmi sayar. Zamanlaması kapalı olan ya da su tamamlama, su değişimi veya yem için kullandığınız bir kafa sayılmaz. Bkz. [Tüketim](/help/mobile-dosing#consumption).

### Bir kafa hâlâ dozluyor olabilirse {#dos-held-head}

Elle yapılan bir dozlamadan sonra Cora Max kafayı durdurur ve durduğunu kontrol eder. Bunu doğrulayamazsa kırmızı bir uyarı bunu söyler: *Cora, İyot kafasının manuel dozlamadan sonra durduğunu doğrulayamadı; hâlâ dozluyor olabilir. Apex Fusion'ı hemen açın ve kafayı yeniden Auto konumuna alın. Cora onu durdurmayı denemeye devam ediyor.* Ayrıca bir kez kritik bir bildirim gelir, *İyot: hâlâ dozluyor olabilir*. Apex Fusion'ı açın ve kafayı yeniden Auto konumuna alın. Artık Manual On konumunda değilse, uyarıdaki düğmeyle uyarıyı temizleyin ve **İyot için uyarı silinsin mi?** sorusunu onaylayın. Cora o zaman denemeyi bırakır ve Apex'e hiçbir şey gönderilmez. Telefonda istek, akvaryumun Cora Max'i üzerinden gider: *Cora Max'ten uyarıyı temizlemesi istendi. Cora Max bunu yapınca burada kaybolur.*

Apex'in ağının dışındayken **Doldur** ile **Duraklat** ya da **Sürdür** de akvaryumun Cora Max'i üzerinden gider ve Cora sonucu geri okur. Yanlarında *Cora Max en son 14:05 saatinde yanıt verdi.* yazar. Bu eskiyse *Şu anda yanıt vermiyor olabilir; şimdi gönderilen bir değişiklik beklemede kalabilir veya iptal edilebilir.* eklenir.

### Her kafanın ne için kullanıldığı {#dos-head-use}

Cora'nın ne yaptığını bilmesi ve ondan doğru söz etmesi için her kafaya bir **kullanım amacı** verin. Seçenekler **Takviye**, **Su değişimi: yeni tuzlu su girişi**, **Su değişimi: eski su çıkışı**, **Kalkwasser**, **Kalsiyum reaktörü**, **Yem**, **Su tamamlama** ve **Diğer**'dir. Bunu kafanın ayarlarında **Kullanım amacı** altında ayarlayın.

İki su değişimi kullanım amacı **çiftler** halinde gelir. Bir kafanın **Eşleştirilmiş kafa**'sını suyu diğer yöne taşıyan kafaya ayarlayın, Cora da ikisini tek bir su değişimi çifti olarak ele alır.

Her kullanım amacı için bir kap 1.000 L'ye kadar olabilir. Apex'in kendisi yalnızca 150 L'ye kadar sayar, bu yüzden bunun üstünde Cora kabı kafanın dozladığından kendisi izler. Kurarken **Toplam Hacim**'i girin. Cora ayrıca Apex'in kendi sayacını zaman zaman sıfırlar ve Etkinlik günlüğü bunu *Apex'in kendi sayacı 150 L'ye sıfırlandı* olarak gösterir.

Takviye ve Yem dışındaki her kafanın ayrıca bir **Elle verilecek en büyük dozaj** sınırı vardır, böylece bir yazım hatası elle bir dozu kastettiğinizden çok daha büyük bir şeye çeviremez. Takviye ve Yem kafaları bunun yerine küçük, sabit bir sınırı korur. Bu sınır ayarlandıktan sonra kafanın, varsayılan günde 10 mL'nin yerine geçen bir **Otomasyonlar ve Asistan için günlük sınır** değeri de olabilir.

## Red Sea ReefBeat {#red-sea}

Her Red Sea ünitesinin yaptığı işe uyan bir sayfası vardır:

| Ünite | Sayfada | Yapabilecekleriniz |
|---|---|---|
| [ReefDose](#reefdose) | Her kafa, kabı ve ne dozladığı | Dozaj yapma, günlük dozu değiştirme |
| [ReefRun](#reefrun) | Ana pompa ve skimmer pompası hızı ve durumu | Hızı değiştirme, bir pompayı açıp kapatma |
| [ReefMat](#reefmat) | Gün ve metre olarak kalan rulo | Matı ilerletme, **ReefMat ayarları**'nı ayarlama, yeni bir rulo kaydetme |
| [ReefATO+](#reefato) | Depo seviyesi ve su tamamlama etkinliği | Bir depo uyarısı kurma |



Ünitenin ağından uzaktayken Cora Mobile Red Sea komutlarını akvaryumdaki bir Cora Max üzerinden gönderir. Bunu hiçbir Cora Max yapamıyorsa sayfa bunu söyler ve hiçbir şey gönderilmez.

## ReefDose {#reefdose}

![Cora Mobile'da bir ReefDose 4 sayfası](img/mobile-reefdose.webp "Durum, kafalar ve bugünün toplamı, tüketim için dozaj pompasını kullan, ardından her dozaj kafası.")

Her kafa için **Günlük dozaj** ve **Şişede kalan** değerlerini ayarlayabilir, **Şimdi dozajla**'yı çalıştırabilir ve **Zamanlamayı etkinleştir** diyebilirsiniz. Dolum uyarıları, [Dozaj pompası uyarıları](#doser-alerts) bölümünde anlatıldığı gibi üç nokta menüsündeki **Uyarılar** ile kafa başına kurulur. Bir kafada **Şu olarak sayılır** ürünü varsa, kafadaki **Ürün kartını aç** o ürünün sayfasına götürür.

Her kafanın başlangıçta günde 300 mL olan bir **En yüksek günlük doz** değeri vardır. Otomasyonların, Asistan'ın, sesin ve sizin ayarladığınız günlük dozun bir günde en çok ne kadar dozlayabileceğini sınırlar. **En yüksek günlük doz** kutucuğuna dokunun, günlük mL değerini girin (0'dan büyük, en çok 10.000) ve kaydedin ya da **Varsayılanı kullan**'a dokunun. Sınırın üstünde Cora *40 mL, bu kafanın 30 mL'lik en yüksek günlük dozunun üzerinde. Önce bu kafanın ayarlarından en yüksek günlük dozu yükselt.* der. Diğer dozlayıcılar bu ayarı paylaşır. Bir Versa 500 mL ile başlar. Bir Neptune DŌS'un, başlangıçta 10 mL olan kendi **Otomasyonlar ve Asistan için günlük sınır** değeri vardır.

**Dozaj** bölümü **Yaklaşan dozlar**'ı, her kafanın bugün ne dozladığını (**Bugün şimdiye kadar dozlanan**) ve **Son 7 gün** ya da **Toplam** için **Kafa başına dozlanan**'ı gösterir. Cora bunu bir Cora Max ya da telefonunuz ev ağınızdayken okur.


## ReefRun {#reefrun}

ReefRun ana pompaları ve skimmer pompalarını kontrol eder. Bir dalga pompası değildir. Bir pompanın hızını değiştirebilir, onu açıp kapatabilir ve skimmer ayarlarını düzenleyebilirsiniz.


## ReefMat {#reefmat}

ReefMat sayfası gün ve metre olarak ne kadar rulo kaldığını gösterir. Matı elle ilerletmek için **Şimdi ilerlet**'e dokunun. Cora önce **Mat şimdi ilerletilsin mi?** diye sorar. Rulo için bir dolum uyarısı da kurabilirsiniz.

Üç nokta menüsünde **Ayarlar**'ı açın ve **ReefMat ayarları**'ya dokunun:

- **Zamanlanmış ilerletme**, sayfada zaten bulunan otomatik ilerletme sensöründen ayrı, sabit zamanlı bir ilerletmeyi açar. Açın ve ne sıklıkla ve her ilerletmenin matı ne kadar taşıyacağını ayarlayın.
- **ReefMat modeli** ve **Motor konumu** (**Sol** ya da **Sağ**), Cora'ya hangi üniteye ve yöne sahip olduğunuzu söyler.

Yeni bir rulo taktıktan sonra bunu **Yeni rulo** ile Cora'ya bildirin: kalınlığı ve biliyorsanız dış çapı. **Şimdi ilerlet** yalnızca zaten takılı olan matı ilerletir.

## ReefATO+ {#reefato}

ReefATO+ sayfası depo seviyesini ve son su tamamlamaları gösterir. Üç nokta menüsündeki **Uyarılar** ile bir depo uyarısı kurun. Cora deponun kaç gün yeteceğini son su tamamlama kullanımından tahmin eder ve bunu asistana da sorabilirsiniz.

### Süreli dolum {#reefato-timed}

**Su tamamlamayı başlat** ve **Su tamamlamayı durdur** düğmelerinin yanında süreli bir su tamamlama vardır. 1 ile 60 saniye arasında bir değer seçin (başlangıçta 10) ve **10 saniye doldur**'a dokunun. Cora **Süreli dolum başlatılsın mı?** diye sorar: *RO/DI suyu 10 saniye boyunca tanka akar, sonra Cora Max pompayı durdurur.* Sonra *10 saniye dolduruluyor. Süre dolunca Cora Max pompayı durdurur.* der. Süreli dolum her zaman akvaryumun Cora Max'i üzerinden internetle çalışır, bu yüzden çevrimiçi bir tane olmalıdır. Yoksa Cora *Süreli dolum internet üzerinden çalışır ve Cora ona ulaşamadı. Hiçbir şey başlatılmadı.* der. Biri çalışırken ikincisi *Bu ReefATO+ üzerinde zaten süreli bir dolum çalışıyor. Yeni bir şey başlatılmadı.* der. Etkinlik günlüğünde **Süreli dolum** görünür.

Sayfa ayrıca cihazın bildirdiği her ölçümü listeler ve her biri bir kuralda kullanılabilir. Ham sızıntı değeri **ATO sızıntı sensörü ham değeri** olarak adlandırılır ve sızıntı sensörü sayılmaz.

## Bir Red Sea ünitesi kendini durdurduğunda {#red-sea-stops}

Bir ünite kendini durdurabilir. Örneğin bir ReefRun pompası skimmer kabı dolduğunda bunu yapar. Bu olduğunda sayfa nedenini söyler ve çözümü önerir:

| Ünite | Sayfada yazan | Dokunun |
|---|---|---|
| ReefRun | Hangi pompanın neden durduğu, örneğin *Kap dolu. Boşaltın, ardından devam edin.* | **Sürdür** |
| ReefRun ya da ReefMat | **Acil durdurma** | **Acil durumu temizle** |
| ReefMat | **Mat sıkıştı**, **Kurulum hatası** ya da **Ayar hatası** | **Sürdür** |
| ReefMat | *Yeni bir rulo yükleyin, sonra Red Sea uygulamasında onaylayın.* | **Zaten yeni bir rulo yükledim** |
| ReefMat | **Sensörün temizlenmesi gerekiyor** | **Sensör temizlendi** |
| ReefDose | Kafanın adıyla birlikte **Kafa arızası** | **Sıfırla** |
| ReefATO+ | **Arızayı Temizle** | **Sürdür** |

Bunlardan bazıları önce onay ister. Ünitenin ağından uzaktayken [Red Sea ReefBeat](#red-sea) bölümünde anlatıldığı gibi akvaryumdaki bir Cora Max üzerinden giderler.

## Dozaj pompası uyarıları {#doser-alerts}

Bir DŌS ve bir ReefDose uyarılarını kendi sayfalarında tutar. [Uyarı eşikleri](/help/mobile-alerts) sayfasının **Kurallar** sekmesinde her dozaj pompası için onu açan bir satır vardır ve bir dozaj pompası uyarısının **Dozaj pompasını aç** düğmesi de sizi buraya getirir.

Bir DŌS sayfasında üç nokta menüsünde **Uyarılar**'a dokunun. Sayfa her kafayı listeler ve her biri için şunları ayarlayabilirsiniz:

- *[kafa] · kalan gün*, örneğin *İyot · kalan gün*: bu kadar günlük stokun altına düşünce uyarı alırsınız
- *[kafa] · kalan*: kapta bu kadarın altında kalınca uyarı alırsınız
- **Atık kabında kalan alan**: eski suyu dışarı alan bir kafa için, atık kabı dolmaya başladığında uyarı alırsınız
- **Kaçırılan dozaj uyarıları**: kafa zamanlanmış bir dozu kaçırdığında size haber veren bir anahtar

Her eşiğin kendi anahtarı vardır, böylece birini kapatıp değerini saklayabilirsiniz. Bitirdiğinizde **Kaydet**'e dokunun.

Bir ReefDose sayfasında üç nokta menüsünde **Uyarılar**'a dokunun. Her kafanın kendi kalan gün eşiği ve anahtarı vardır.

Varsayılanlar ve diğer sarf malzemeleri [Sarf malzemeleri](/help/mobile-consumables) sayfasında.

## Jecod / Jebao pompaları {#jecod}

Pompa sayfası mevcut dalga desenini (mod) ve yoğunluğu gösterir ve ikisini de değiştirebilirsiniz. Cora Mobile'daki her dalga pompası sayfası (Jecod ve Hydor) aynı düzene sahiptir: durum başlık satırında, pompanın adının yanında, ardından güç anahtarı ve **Besleme** bulunan üst kart, ardından **Manuel** ve **Zamanlama** seçenekli bir anahtar ve her biri için bir kart. Anahtar çalışanı *· çalışıyor* ile işaretler ve sayfa onda açılır.

Zamanlamadaki her değişiklik zamanlama düzenleyicisinden geçer ve orada **Uygula**'ya dokunana kadar hiçbir şey gönderilmez. Günlük zamanlama hazırlamak, onu başka pompalardan ya da başka pompalara kopyalamak, kaydetmek ya da paylaşmak [Ekipman zamanlamaları](/help/mobile-schedules) sayfasında.

Pompa bir grubun parçasıysa sayfa onun rolünü gösterir, örneğin **Grubu yönetir**, **Takip eder: eş zamanlı** ya da **Takip eder: dönüşümlü**.

### Besleme duraklatması {#jecod-feeding}

Pompanın sayfasında **Besleme** bölümünden bir besleme duraklatması başlatın: **5**, **10**, **15** ya da **30** dk'ya dokunun. Bazı pompalar duraklatmayı kendileri bitirir ve sayfada *Pompa bunu kendiliğinden bitirir.* yazar.

:::warning Besleme duraklatması sırasında pompanın sayfasını açık tutun
Bazı pompalar bir beslemeyi kendileri bitirmez ve sayfa bunu söyler. Bunlar için ve zamanlamada olan her pompa için Cora Mobile dalga desenini ve zamanlamayı yalnızca pompanın sayfası açık kaldığı sürece geri getirir. Sayfadan çıkarsanız pompa, siz onu yeniden değiştirene ya da **Zamanlama**'ya dokunana kadar besleme modunda durmuş ya da zamanlamasının dışında kalır.
:::

Eviniz bir Cora Max içeriyorsa, süre dolduğunda besleme molasını o bitirir ve pompayı programına döndürür; Cora Mobile kapalı olsa bile. Yukarıdaki uyarı bu durumda yalnızca Cora Max yoksa geçerlidir.

Bir besleme başlatmak için Bluetooth bir pompanın telefonunuzun menzilinde, bir ağ pompasının da ağınızda olması gerekir.

### Arıza kontrolleri {#jecod-fault-checks}

**Arıza kontrolleri**, sıkışmış ya da kuru çalışan bir pompa gibi bir arıza konusunda sizi uyarabilmek için Cora'nın pompayı ne sıklıkla yeniden okuyacağını ayarlar. Kapalıya ayarlarsanız o pompa için bu uyarılar durur. Arıza kontrolleri akvaryumda bir Cora Max gerektirir. Seçiminiz kaydedilir ve bir Cora Max eklendiğinde kontroller başlar. **Bunu bu akvaryumdaki her pompa için kullan**, ayarı hepsine kopyalar.

### Başka bir pompanın tersine çalıştırma {#jecod-anti-sync}

Program düzenleyicide **Ters senkron al**, aynı akvaryumdaki başka bir Jecod pompasının gününü bu pompanın düzenleyicisine, çalışan her hız ters çevrilmiş olarak yükler: oradaki %30 burada %70 olur. Durma ve besleme dönemleri olduğu gibi kalır. Diğer pompayı **Hangi pompanın tersine çalışsın?** penceresinde seçin. **Uygula**'ya dokunana kadar bu pompaya hiçbir şey gönderilmez. Akvaryumdaki başka hiçbir Jecod pompasının programı yoksa Cora *Bu tanktaki başka hiçbir Jecod pompasının tersine çalışılacak bir programı yok.* der.

Bir Jecod dozaj pompası, her kafanın planını yalnızca okunur olarak gösteren bir sayfa ve bir **Tüketim** kartı açar: **Tüketim için dozaj pompasını kullan** pompa için tek bir anahtardır ve her kafanın kendi **Şu olarak sayılır** ürünü vardır. Reef Buddy, programı açık olduğu ve her gün dozladığı sürece bir kafanın zamanlamasının günlük hacmini sayar. Bkz. [Tüketim](/help/mobile-dosing#consumption).

## AquaWiz {#aquawiz}

AquaWiz kartı alkalinite ölçümlerinizi ve üniteniz bildiriyorsa pH'ı gösterir. Cora bir AquaWiz'i kontrol edemez, bu yüzden ayarlarını AquaWiz uygulamasında değiştirin.

Cihaz sayfasındaki **Denetleyici** bölümünde Cora, kontrolörün bildirdiklerini gösterir; her satır yalnızca kontrolör bildiriyorsa görünür:

- hedef KH;
- ne kadar alkalinite takviyesi kaldığı ve kontrolörde belirlediğiniz uyarı seviyesi (örneğin *100 mL altında düşük*);
- 1 dKH için kaç mL gerektiği (örneğin *dKH başına 48 mL doz*);
- ölçüm başına en yüksek doz (*Ölçüm başına en fazla 20 mL*);
- yazılım sürümü.

Ölçümlerin altında kart, sonuncusunun ne zaman ölçüldüğünü (örneğin *Ölçüm: 14:00*) ve nereden geldiğini söyler: **Cora Max cihazınızdan saatlik** ya da **AquaWiz bulutundan, 12 saatte bir**. Ayrıca **pH değişimi**ni de gösterir. Sayfayı açmak yeni bir ölçüm ister, **Şimdi oku** da yeniden ister; en fazla 15 dakikada bir. Bir ölçüm değişmediyse bu normaldir: ünite ölçümü yalnızca ara sıra yapar.

Kart ayrıca pompayı ve pH probunu gösterir. Pompa arıza bildirdiğinde, pH probu bozulduğunda ya da ömrünün sonuna yaklaştığında Cora sizi uyarır. Bu, Cora Max olsun olmasın her AquaWiz için geçerlidir. Bir Cora Max üniteyi her saat okuyorsa kart su kutusu seviyesini de gösterir ve seviye bir saatten uzun süre düşük ya da yüksek kalırsa Cora sizi uyarır.

Üniteniz kabını izliyorsa Cora takviye azaldığında, kontrolörde belirlediğiniz uyarı seviyesinde sizi uyarır. Bunu yine [Uyarı eşikleri](/help/mobile-alerts) sayfasındaki kuralından değiştirebilirsiniz ve değişikliğiniz korunur.

Bir kural ya da sahne, **AquaWiz'i şimdi oku** adımıyla yeni bir okuma isteyebilir. AquaWiz başına en çok 15 dakikada bir okur ve daha erken çalışan bir kural okumayı atlar.


## EcoTech, GNC, ATI, Inkbird, Hydor ve kameralar {#ecotech-inkbird-cameras}

Bunların kendi sayfaları vardır:

- EcoTech Radion ışıkları ve Versa dozaj pompaları: [EcoTech ışıkları ve dozaj pompaları](/help/mobile-ecotech)
- GNC ışıkları (BluRay X): [GNC ışıkları](/help/mobile-gnc)
- ATI Straton X ışıkları: [ATI Straton X ışıkları](/help/mobile-straton)
- Hydor Koralia Wi-Fi dalga pompaları: [Hydor Koralia Wi-Fi pompaları](/help/mobile-hydor)
- Inkbird oda havası monitörleri yalnızca ölçüm bildirir, bu yüzden kontrol edilecek bir şey yoktur: [Ekipmanınızı bağlama](/help/mobile-connections#inkbird-room-air-monitor)
- Kameralar ve Skimmer Gözcüsü: [Kameralar ve Skimmer Gözcüsü](/help/mobile-cameras)


## Bir şeyi değiştirdikten sonra ne olur {#what-happens-after-you-change-something}

Her değişiklik, geldiği yüzeyle birlikte [Etkinlik günlüğü](/help/mobile-activity) içine kaydedilir. Bir cihaz bir değişikliği kabul etmezse bu da orada kaydedilir.
