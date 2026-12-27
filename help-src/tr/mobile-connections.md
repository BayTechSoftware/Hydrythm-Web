---
title: Ekipmanınızı bağlama
description: Bir Neptune Apex, Red Sea ReefBeat, Jecod ya da AquaWiz ünitesini Cora'ya nasıl bağlayacağınız.
section: Cora Mobile
reviewed: 2026-12-22
order: 12
group: Equipment
---

Bu sayfa her ekipman markasını Cora'ya nasıl bağlayacağınızı ve her bağlantının neye ihtiyaç duyduğunu gösterir. Hepsi aynı şekilde başlar: **Cihazlar → Cihaz ekle**, ardından **Cora ürünleri** ya da **Diğer markalar**'ı ve sonra markayı seçin.

![Cihaz ekle'deki marka listesi](img/mobile-add-device-brands.webp "Marka listesi.")


| Marka | Ne açılır | Cora Max olmadan |
|---|---|---|
| Cora | Wi-Fi ya da Bluetooth üzerinden yeni bir Cora Max araması | |
| Neptune Apex | Bir ağ taraması ya da IP adresi, ardından hangi akvaryumlara hizmet ettiği | Yalnızca yerel |
| Red Sea | Ağınızda bir tarama, ardından her ünitenin hangi akvaryuma ait olduğu | Yalnızca yerel |
| Jecod / Jebao | Ağınızda bir tarama ya da Bluetooth | Yalnızca yerel |
| AquaWiz | AquaWiz girişiniz | Çalışır |
| EcoTech | Radion ışıkları ve Versa dozaj pompaları için bir Bluetooth taraması. [EcoTech ışıkları ve dozaj pompaları](/help/mobile-ecotech) sayfasına bakın | **Cora Max Gerektirir** |
| GNC | Işık için bir Bluetooth taraması, sonra isteğe bağlı olarak bir GNC hesabı seçimi. Bkz. [GNC ışıkları](/help/mobile-gnc) | **Cora Max Gerektirir** |
| ATI | Işık için bir Bluetooth taraması, Reef Pilot uygulaması kapalıyken. Bkz. [ATI Straton X ışıkları](/help/mobile-straton) | **Cora Max Gerektirir** |
| Inkbird | Oda havası monitörünüz için bir Bluetooth taraması | **Cora Max Gerektirir** |
| Hydor | Hydor girişiniz ya da pompanın adresi, sonra Cora Max'in Wi-Fi'sinde bir tarama. Bkz. [Hydor Koralia Wi-Fi pompaları](/help/mobile-hydor) | **Cora Max Gerektirir** |
| Kamera | Wyze, Tapo, Sonoff ya da başka bir RTSP kamera. [Kameralar ve Skimmer Gözcüsü](/help/mobile-cameras) sayfasına bakın | **Cora Max Gerektirir** |

## Cora Max olmadan: yalnızca yerel {#local-only}

Neptune Apex, Red Sea ve Jecod ekipmanı ev ağınızdadır (ya da Bluetooth'ta). Cora Max'iniz yoksa (ya da eklediğiniz akvaryumda yoksa) bu markaların ekleme ekranında *Bu entegrasyon, Cora Max olmadan yalnızca Mobile uygulamasında yerel olarak çalışır.* yazar. Bunun anlamı şudur:

- Telefonunuz, Cora Mobile aynı ağda açıkken ya da Bluetooth menzilindeyken ekipmanı okur ve kontrol eder.
- Evden uzaktayken telefonunuzun kaydettiği son ölçümleri görürsünüz ve onu kontrol edemezsiniz.

Akvaryumdaki bir Cora Max bu ekipmanı gece gündüz okur ve siz uzaktayken komutlarınızı iletir. AquaWiz'e üreticinin kendi hizmeti üzerinden ulaşılır, bu yüzden Cora Max olmadan her yerden çalışır. **Cora Max Gerektirir** işaretli satırlar, akvaryumda bir Cora Max olana kadar soluk görünür. Ayrıntılar [Birden fazla Cora cihazı](/help/mobile-multi-device) sayfasında.

## Neptune Apex {#neptune-apex}

Cora, Apex'inizi problar, prizler ve taktığınız tüm genişletme modülleri dahil yerel ağınız üzerinden okur.

1. **Cihazlar → Cihaz ekle → Neptune Apex** yoluna gidin.
2. **APEX için Ağı Tara**'ya dokunun ve Apex'inizi seçin ya da adresini **Veya IP'yi elle girin:** altına yazın.
3. **Apex girişi (yalnızca Apex'te bir tane ayarladıysanız):** alanını doldurun. Bir şifre ayarlamadıysanız şifreyi boş bırakın.
4. **APEX'ten parametreleri yükle**'ye dokunun ve **Takip edilecek parametreler** altında istediklerinizi işaretleyin.
5. **Sorgulama Sıklığı**'nı ayarlayın. Onu kapalı bırakmayın: sorgulama kapalıyken Apex'i hiçbir şey okumaz ve ölçümleri eskir.
6. **Devam et**'e dokunun. Cora önce girişi dener. Apex yanıt verip girişi reddederse bir mesaj **Apex bu girişi reddetti** der: kullanıcı adını ya da şifreyi düzeltmek için **İptal**'e, devam etmek için **Yine de kaydet**'e dokunun. Cora Apex'e ulaşamazsa (örneğin evde değilseniz) testi atlar. Sonra **Bu Apex hangi akvaryumlara hizmet veriyor?** altında her akvaryumu işaretleyin ve **Kaydet**'e dokunun. Bir Apex birden fazla akvaryuma hizmet edebilir.

Tarama hiçbir şey bulamazsa telefonunuzun Apex ile aynı Wi-Fi'de olduğunu kontrol edin ya da IP adresini kendiniz girin.

Apex'inizin web sayfası 80 dışında bir port kullanıyorsa (Apex'te **Network Setup**, **HTTP Port**), tarama 81, 8080, 8000, 8081 ve 88 portlarını da dener ve Cora portu adresle birlikte saklar. Adresi kendiniz girerken portu iki noktadan sonra yazın, örneğin `192.168.1.50:81`.

Bağlandıktan sonra Apex'inizin bildirdiği her prob panoya koyabileceğiniz bir kaynak olur. Prizler kontrol olarak görünür ve takılı her genişletme modülü kendi cihaz kutucuğunu alır. Kendi Apex programınız tam olarak ayarladığınız gibi çalışmaya devam eder. Neleri kontrol edebileceğiniz [Ekipmanınızı kontrol etme](/help/mobile-device-control#neptune-apex) sayfasında.

## Red Sea ReefBeat {#red-sea-reefbeat}

Cora, yerel ağınızdaki ReefBeat ekipmanıyla konuşur. **ReefDose**, **ReefATO+**, **ReefMat** ve **ReefRun**'ı destekler.

1. Üniteyi önce Red Sea'nin ReefBeat uygulamasında kurun ve telefonunuzla aynı ağda olduğunu kontrol edin.
2. **Cihazlar → Cihaz ekle → Red Sea** yoluna gidin. Cora ağınızı tarar.
3. Her ünitenin hangi akvaryuma ait olduğunu seçin.

Bir Red Sea ünitesi tek bir akvaryuma hizmet eder. Farklı birini seçmek onu oraya taşır.

Her ünite kendi cihaz sayfasını alır ve ölçümleri kaynak olur. ReefDose kafalarını ve kaplarını, ReefATO+ deposunu ve dolumlarını, ReefMat kalan günlerini, ReefRun da pompa durumunu bildirir. Her sayfanın neler yapmanızı sağladığı [Ekipmanınızı kontrol etme](/help/mobile-device-control#red-sea) sayfasında.


## Meross uzatma prizleri {#meross}

Cora, bir Meross uzatma prizinin prizlerini Cora Max'iniz üzerinden açıp kapatabilir. Önce uzatma prizini Meross uygulamasında kurun, sonra **Cihazlar → Cihaz ekle → Diğer markalar → Meross** yolunu izleyip Meross hesabınızla giriş yapın. Bkz. [Meross uzatma prizleri](/help/mobile-meross). Cora, Meross ile bağlantılı değildir.


## Jecod / Jebao {#jecod}

Cora Jecod pompalarına bağlanır ve onları okuyup kontrol edebilir. Birini **Cihazlar → Cihaz ekle → Jecod** yolundan ekleyin. Bir Jecod pompası Cora'ya iki yoldan biriyle ulaşır ve onunla ne yapabileceğinizi bu belirler.

![Cora Mobile'da henüz pompa bulunamamış Pompa ekle ekranı](img/mobile-connections.webp "Henüz hiçbiri görülmedi: tarama neye ihtiyaç duyduğunu ve bir pompanın neden bir taramayı kaçırabileceğini açıklar.")

**Ağınız üzerinden.** Tarama kendini duyuran pompaları bulur, bu yüzden adres yazmanız gerekmez. Bir ağ pompasını, gücü açık ve ulaşılabilir olduğu sürece okuyabilir ve yönetebilirsiniz. Bu, telefonunuzun aynı ağda olması ya da o ağdaki bir Cora Max'in komutlarınızı iletmesi demektir. Evden uzaktaysanız ve yerinde Cora Max yoksa bir ağ pompasını görebilirsiniz ama kontrol edemezsiniz.

:::note Bir pompa ilk taramayı sık sık kaçırır
Pompalar bir taramaya yanıt verip bir sonrakini kaçırır. Sizinki listede yoksa ulaşılamayacağına karar vermeden önce yeniden tarayın.
:::

Bir arama hiçbir şey bulamazsa sonuç Wi-Fi üzerinden kontrol ettiği adresleri gösterir. Jebao uygulaması pompanız için farklı bir adres gösteriyorsa telefonunuz başka bir ağdadır. Bir misafir ya da IoT ağı ya da yalnızca 5 GHz bant bu pompaları görmez. iPhone'da Cora'nın Wi-Fi'nizdeki pompaları görmesi için Yerel Ağ erişimi de gerekir. Bu erişim olmadan liste boş kalır ve hata görünmez, bu yüzden sonuç bunu açıklar ve onu yeniden açmak için **Ayarları Aç**'ı önerir. Oraya istediğiniz zaman [Ayarlar](/help/mobile-settings) sayfasında anlatılan **Ayarlar → Cihaz erişimi** yolundan da ulaşabilirsiniz.

**Bluetooth üzerinden.** Bazı pompalara yalnızca yakınında duran bir telefondan ulaşılabilir. Pompanın sayfası bunu söyler ve okuduğu son ayarları ve ne kadar eski olduklarını gösterir. Cora'nın bunun için Bluetooth iznine ihtiyacı vardır. Bluetooth bir pompa eklemeden önce izni verin, yoksa Cora pompayı hiç bulamaz.

:::warning Bluetooth bir pompanın yakınında olmanız gerekir
Sayfası Cora'nın okuduğu son ayarları ve ne kadar önce okuduğunu gösterir. Herhangi bir şeyi değiştirmek, bir besleme duraklatması başlatmak bile, pompanın menzilde olmasını gerektirir. Yakınında durun ve sayfayı yeniden açın.
:::

İki bağlantıyla da canlı durum, mod ve yoğunluk, besleme duraklatması ve günlük zamanlama elde edersiniz. Telefonunuzdan başlatılan bir besleme duraklatması bazı pompalarda pompanın sayfasının açık tutulmasını gerektirir. Ayrıntılar [Ekipmanınızı kontrol etme](/help/mobile-device-control#jecod) sayfasında, günlük zamanlama da [Ekipman zamanlamaları](/help/mobile-schedules) sayfasında anlatılır.

## AquaWiz KH Controller {#aquawiz-kh-controller}

Cora bir AquaWiz KH kontrolöründen alkaliniteyi AquaWiz'in bulutu üzerinden okur, bu yüzden evden uzaktayken çalışır ve Cora Max gerektirmez. Cora Max saatlik ölçüm ekler: bkz. [Cora AquaWiz'inizi nasıl okur](#how-cora-reads-aquawiz).

1. **Cihazlar → Cihaz ekle → AquaWiz** yoluna gidin.
2. AquaWiz uygulamasında kullandığınız AquaWiz hesabıyla giriş yapın ve **Bağlan**'a dokunun.
3. Akvaryumu seçin, **pH'ını da oku**'yu kontrol edin (pH bildiren bir ünitede başta açıktır) ve **Cora'ya Bağla**'ya dokunun.

Cora kontrolörlerinizi bulabilsin diye yalnızca bir kez giriş yaparsınız. Sonrasında Cora yalnızca AquaWiz kullanıcı adınızı saklar: şifre yok, giriş belirteci yok. Yenilenecek bir şey olmadığı için Cora sizden asla yeniden giriş yapmanızı istemez ve **Otomatik olarak bağlı kal** düğmesi de yoktur. AquaWiz daha sonra bu kullanıcı adının artık kontrolöre sahip olmadığını bildirirse kartı turuncuya döner ve yeniden bağlamanızı söyler: **AquaWiz Ekle**'yi açın ve bir kez daha giriş yapın.

Kaynak olarak alkaliniteyi alırsınız. Üniteniz bildiriyorsa ve **pH'ını da oku** açıksa pH da gelir. İlk ölçümünüz bağlar bağlamaz, son 6 saatlik geçmişle birlikte gelir. Sonrasında AquaWiz'in Cora hizmeti 12 saatte bir ölçüm gönderir; bu AquaWiz'in sınırıdır, yani oradan gelen bir ölçüm yarım güne kadar eski olabilir. Akvaryumdaki bir Cora Max, ulaşabildiğinde kontrolörü her saat kendisi de okuyabilir. Her ölçümün ne zaman yapıldığını ve nereden geldiğini görmek için cihazın sayfasını açın, yenisi için **Şimdi oku**'ya dokunun (en fazla 15 dakikada bir). AquaWiz kartının ne gösterdiği ve uyarıları [Ekipmanınızı kontrol etme](/help/mobile-device-control#aquawiz) sayfasında.

Kontrolörü başka bir akvaryuma taşımak için **Cihazlar** içinde sayfasını açın, üç nokta menüsünde **Ayarlar**'a, sonra **Akvaryumlar** altında **Değiştir**'e dokunun. AquaWiz'e yeniden giriş yapmanız gerekmez.

:::note Cora yalnızca kullanıcı adınızı saklar
Cora şifrenizi yalnızca bağlama sırasında bir kez kullanır ve saklamaz. AquaWiz şifrenizi değiştirmek Cora'nın bağlantısını kesmez. Bağlantıyı kaldırmak Cora'nın kontrolörü okumasını durdurur ve kullanıcı adınızı unutturur; sizi AquaWiz uygulamasından çıkarmaz. Mevcut ölçümleriniz korunur.
:::

### Cora AquaWiz'inizi nasıl okur {#how-cora-reads-aquawiz}

Cora bir AquaWiz'e en fazla üç yolla ulaşır ve bu yollar birlikte çalışır.

| Yol | Cora'ya ne verir | Ne sıklıkla |
| --- | --- | --- |
| AquaWiz girişiniz | Bağlarken bir kez, kontrolörlerinizi bulmak için kullanılır. Sonrasında Cora yalnızca kullanıcı adınızı saklar. | Bir kez |
| AquaWiz'in Cora hizmeti | En son KH ve pH ölçümü, son 6 saatlik geçmiş ve kontrolörün ayarları (hedef KH, dozaj gücü, kalan takviye, pompa ve pH probu durumu, yazılım sürümü). | Bağladığınızda, sonra 12 saatte bir (AquaWiz sınırı) ve cihaz sayfasını açtığınızda ya da **Şimdi oku**'ya dokunduğunuzda (en fazla 15 dakikada bir) |
| Akvaryumdaki bir Cora Max | Kontrolörü kendi Wi-Fi'si üzerinden doğrudan okur ve su kutusu seviyesi uyarıları ekler. | Her saat |

Cora Max olmadan ölçümler 12 saatte bir gelir, bu AquaWiz'in sınırıdır; yani bir ölçüm yarım güne kadar eski olabilir. **Saatlik ölçüm mü istiyorsunuz? Akvaryumunuza bir Cora Max ekleyin.** [Cora Max'e göz atın](https://coraiq.tech/tr/#max) ve [kurun](/help/max-setup). Kontrolörün Cora Max'in Wi-Fi menzilinde olmasını ve yerel erişimli kontrolör yazılımını gerektirir. Ayrıntılar [Cora Max ile saatlik okuma](/help/max-device-control#aquawiz-hourly) sayfasında.

Cihaz kartı her ölçümün nereden geldiğini gösterir: **Cora Max cihazınızdan saatlik** ya da **AquaWiz bulutundan, 12 saatte bir**.

Cora kontrolörünüzün saatlik geçmişinin tamamını saklar. Bağladığınızda 30 güne kadar geriye dönük doldurur, böylece grafikleriniz boş başlamaz.


## Inkbird oda havası monitörü {#inkbird-room-air-monitor}

Cora bir Inkbird IAM-T1 ya da IAM-T2 oda havası monitörünü okur. Akvaryumdaki bir Cora Max onu Bluetooth üzerinden okur ve Cora monitöre asla bir şey yazmaz. Akvaryumda bir Cora Max olana kadar satırda **Cora Max Gerektirir** görünür.

1. **Cihazlar → Cihaz ekle → Inkbird** yoluna gidin. Cora yakındaki monitörleri tarar. Bluetooth açık olmalı ve Cora için izin verilmiş olmalıdır.
2. Sizinkini seçin ve **Akvaryuma bağla**'ya dokunun. Hiçbiri görünmezse yaklaşın ve **Yeniden tara**'ya dokunun.

Monitörün sayfası son ölçümünü gösterir. **Örnekleme aralığı**, bir Cora Max'in onu ne sıklıkla okuyacağını ayarlar. Bir Cora Max onu okuyana kadar sayfada **Cora Max bekleniyor** yazar. Sessizleşirse **Veri göndermiyor** gösterir ve Cora sizi uyarır. Oda ölçümleri [Reef Buddy](/help/mobile-reef-buddy)'yi de besler. Durdurmak için üç nokta menüsünden **Cihazı kaldır**'a dokunun. Cora Max onu okumayı bırakır ve geçmiş kalır.

## Elle kaydetme {#logging-by-hand}

Bazı parametreler ekipmandan değil, bir test kitinden gelir. Bir sonuç girmek için panoda akvaryum adının altındaki **Test kaydet**'e dokunun.

Elle kaydettiğiniz ölçümler diğerleri kadar sayılır. Widget'larda kendi kaynakları ve yaşlarıyla görünürler ve Reef Buddy'yi beslerler. Cora, iki kaynağın uyuşmadığını size söylerken problarınızı da onlara göre kontrol eder.

## Bir bağlantı çalışmayı bırakırsa {#if-a-connection-stops-working}

Cihaz satırı ne tür bir sorun olduğunu söyler. Ona [Cihaz ekleme, düzenleme ve kaldırma](/help/mobile-devices#health) sayfasındaki tablodan bakın. Orada olmayan her şey için [Sorun giderme](/help/troubleshooting) sayfasına bakın.
