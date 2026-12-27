---
title: Otomasyonlar ve sahneler
description: Cora'nın bir ölçüm, uyarı, besleme, saat ya da çevrimdışı kalan cihaz karşısında kendi başına harekete geçmesini sağlayın ve eylemleri tek dokunuşluk sahnelerde toplayın.
section: Cora Mobile
reviewed: 2026-12-23
order: 26
group: Alerts and automation
twin: max-automation
---

Otomasyon, Cora'nın sizin için çalıştırdığı bir kuraldır: *bu olduğunda şunu kontrol et, sonra bunu yap.* Sahne ise birkaç eylemi, istediğinizde çalıştırdığınız tek bir şeyde toplar.

**Ayarlar**'a gidin ve **Otomasyonlar** kutucuğuna dokunun. Sahnelerin kendi sayfası vardır: **Sahneler** kutucuğuna dokunun. İkisi de panoda **Bu akvaryum için daha fazlası → Kontrol** altında da bulunur.

![Cora Mobile'da Otomasyonlar ekranı](img/mobile-automation.webp "Her kuralın kendi anahtarı vardır.")

**Otomasyonlar** ve **Sahneler** iki ayrı sayfadır; bir **Yeni otomasyon** ya da **Yeni sahne** düğmesi bulunur. Her kural tek satırlık bir özet, bir etkinleştirme anahtarı ve onu **Düzenle**mek ya da **Sil**mek için bir menü gösterir. Henüz çalışmamış bir kural bunu söyler.

:::warning Kurallar gerçek ekipman üzerinde çalışır
Bir kural bir pompayı açıp kapatıyorsa, siz izlemiyorken de pompa açılıp kapanır. Her seferinde bir kural oluşturun ve bir sonrakini eklemeden önce beklediğiniz şeyi yaptığını kontrol edin.
:::

## Bir kuralın yapısı {#shape}

Her otomasyonun üç parçası vardır.

- Tetikleyici onu uyandırır.
- Koşulların da doğru olması gerekir.
- Eylemler, ardından sırayla yaptığı şeylerdir.

![Cora Mobile'da boş bir Yeni otomasyon formu](img/mobile-rule-builder.webp "Yeni bir otomasyon: tetikleyiciler, Eğer koşulları, Sonra eylemleri, Aksi halde eğer ve Aksi halde, ardından bekleme süresi ve zaman aralığı.")

## Bir kuralı ne uyandırabilir {#triggers}

**Ne zaman: herhangi bir tetikleyici** altına bir ya da daha fazla tetikleyici ekleyin. Herhangi biri kuralı başlatır.

| Tetikleyici | Ne zaman çalışır |
|---|---|
| **Bir parametre değiştiğinde** | Bir parametre belirlediğiniz bir değeri geçtiğinde. **Yön**'ü seçin: **Yükseliyor**, **Düşüyor** ya da **Her değişiklik** |
| **Bir uyarı tetiklendiğinde** | Bir uyarı **Tetiklendiğinde**, **Temizlendiğinde** ya da ikisinde de. Hangi uyarı olduğunu **Uyarı türü** içinde seçin, bir sonraki liste gösteriyor |
| **Günün belirli bir saatinde** | Kendi saat diliminizde günün bir saatinde |
| **Bir cihaz çevrimdışı olduğunda** | Bir Cora cihazı (örneğin Cora Max'iniz) **Çevrimdışı** olduğunda, yeniden **Çevrimiçi** olduğunda ya da her iki durumda |
| **Bir priz açıldığında veya kapandığında** | Kim açıp kapatırsa kapatsın, bir priz durum değiştirir. **Priz**'i (tüm akvaryumlarınızın prizleri listelenir) ve **Ne zaman** alanını seçin: **açılır**, **kapanır** ya da **açılır veya kapanır** |
| **Bir besleme başladığında** | Akvaryumda bir besleme başladığında. **Besleme kaynağı**'nı seçin: **Herhangi bir besleme**, **Neptune Apex besleme döngüsü**, **Jecod pompa beslemesi** ya da **Cora'nın başlattığı bir besleme** (Cora Mobile'dan, bir otomasyondan ya da Cora Assistant'tan). Her beslemede bir pompayı ya da skimmer'ı kapatmak için kullanın |

**Bir priz açıldığında veya kapandığında**, Cora prizin değiştiğini gördüğünde çalışır, bu yüzden açma kapamayı biraz geriden izleyebilir. Açma kapama olmadan otomatik ile elle arasında geçen bir priz sayılmaz. İzlediği prizi kendisi açıp kapatan bir kural, yeniden çalışabilmek için en az 2 dakika bekler. Seçilecek bir şey yoksa *Akvaryumlarında henüz priz bulunamadı.* yazar.
Meross prizleri için de çalışır. Apex prizleri herkese açıktır.

**Bir uyarı tetiklendiğinde** ile **Uyarı türü** şunları sunar:

- **Herhangi bir uyarı**, **Sızıntı**, **Eşik** ve **Değişim hızı**
- **Bir cihaz rapor vermeyi bırakır**: bir cihaz sustu. Cihaz türünü seçin, örneğin Neptune Apex, Red Sea ya da AquaWiz. [Uyarılar](/help/mobile-alerts#stopped-reporting) sayfasındaki aynı *veri göndermiyor* uyarısını kullanır, bu yüzden tetiklenmeden önceki bekleme kendi uyarı ayarınızdır
- **Herhangi bir cihaz sorunu** ya da **Belirli bir cihaz sorunu** ve sonra aşağıdaki listeden istediğiniz sorun
- **Tek bir ölçümle ilgili uyarı**: seçtiğiniz tek bir ölçüm için
- **Skimmer kabı dolu** ve **Skimmer çıktısı değişti** (Skimmer Gözcüsü). **Bir cihaz veri göndermeyi bırakır** için ayrıca EcoTech (ağ, ışık, dozajlayıcı), Kamera, Inkbird, Hydor, GNC ve ATI görürsünüz.

Seçebileceğiniz cihaz sorunları:

- **Trident arızası** ve **Trident NP arızası**
- **DŌS kafası beklemede**, **DŌS dozu atlandı**, **DŌS dozlama arızası** ve **DŌS su değişimi: giriş ve çıkış farklı**
- Bir Jecod dalga pompası arızası
- **AquaWiz pompa arızası**, **AquaWiz su seviyesi**, **AquaWiz pH probu arızalı** ve **AquaWiz pH probunun ömrü bitmek üzere**
- **ReefATO+ arızası**, **ReefMat arızası**, **ReefDose arızası** ve **ReefRun arızası**
- **EcoTech cihaz arızası**, **EcoTech ışığı çok sıcak** ve **EcoTech saati kaymış**
- **GNC ışığı çok sıcak**
- **ATI Straton çok sıcak** ve **ATI Straton saati yanlış**
- **Versa beslemeden sonra hâlâ duraklatılmış**

:::tip Cora Max'iniz düştüğünde haberiniz olsun
**Bir cihaz çevrimdışı olduğunda** ve **Bana bildirim gönder** içeren bir kural, ekipmanınızı okuyan Cora Max'in elektriği ya da Wi-Fi'si kesildiğinde size haber verir. Başka bir markanın ekipmanı için **Bir uyarı tetiklendiğinde** ve ardından **Bir cihaz rapor vermeyi bırakır** seçeneğini kullanın.
:::

## Koşullar {#conditions}

Koşullar eylemlerin çalışıp çalışmayacağına karar verir. **Koşul ekle**'ye dokunun ve bir tür seçin. Bir cihaz ya da priz için cihazın kendisini, tüm akvaryumlarınızdan, her akvaryumun adı altında gruplanmış olarak seçersiniz. Önce akvaryum seçmezsiniz. Ölçümler, uyarılar ve günün saati, önemli olduğu yerde yine **Akvaryum** sorar.

Cora bir akvaryumun cihazlarını okuyamazsa *<akvaryum> kontrol edilemedi.* der ve **Tekrar dene**'yi gösterir. Diğer akvaryumların cihazları listede kalır.

Türler şunlardır:

- **Parametre karşılaştırma**: bir değerin üstünde, altında ya da ona eşit bir ölçüm
- **Parametre bir aralığın içinde / dışında**
- **Uyarı etkin**
- **Priz açık / kapalı**: bir Apex prizi için
- **Bir Meross prizi açık veya kapalı**
- **Cihaz çevrimiçi / çevrimdışı**: **Cihaz türü**'nü seçin, **Cora cihazı** ya da **Bir akvaryumdaki başka bir marka**, sonra cihazı
- **Cihaz çalışıyor, dolduruyor, besleme modunda, duraklatılmış veya bir modda**: bir **Cihaz ve durum** seçin, sonra cihazın o durumda olup olmadığını. Durumlar **Çalışıyor**, **Dolduruyor**, **Besleme modu açık** ve **Duraklatıldı**, her birinin karşıtıyla birlikte. Yakın zamanda rapor vermemiş bir cihaz bilinmiyor sayılır ve koşul o zaman karşılanmaz. Akvaryumdaki hiçbir cihaz ne yaptığını bildirmiyorsa liste *Bu akvaryumdaki hiçbir cihaz henüz ne yaptığını bildirmiyor.* der
- **Günün saati**: 22:00 ile 06:00 gibi bir zaman aralığı
- **Önceki bir adımın sonucuna göre**: önceki bir adımın **TAMAM** mı geçtiğini yoksa **Atlandı** mı olduğunu kontrol eder. "Bunu dene, işe yaramadıysa onun yerine şunu yap" için kullanın
- **Varlık sensörü ışığı**: **Karanlık** ya da **Aydınlık**. Sensör ışık değerini yalnızca birini algıladığı sürece günceller, bu yüzden bir değeri olana kadar koşul karşılanmaz
- **Varlık sensöründe biri var**: **Şu anda**, sensör birini görüyor ya da kimseyi görmüyor
- **Cihaz açık / kapalı**: bir IR cihazı için, bir **Mod** ile. Cora cihazın kendisini değil, gönderdiği son komutu kontrol eder
- Cihaz durumu listesinde ayrıca zamanlı bir modda olan bir ATI Straton kontrolörü (**Zamanlı bir modda**, ya da **Kısık modunda**, **Fotoğraf modunda** gibi) bulunur

Birden fazla koşul varsa **Eşleşme**'yi **Hepsi (VE)** ya da **Herhangi biri (VEYA)** olarak ayarlayın.

## Dallar ve adım başına kontroller {#branches}

Bir otomasyon farklı durumlarda farklı şeyler yapabilir. İlk bloğu **Eğer**'dir. Başka bir durum eklemek için **Aksi halde eğer**'e dokunun ya da geri kalan her şey için bir **Aksi halde** bloğu ekleyin. Cora koşulları sağlanan ilk bloğu çalıştırır.

Bir blok her zaman çalışsın istiyorsanız **Her zaman**'ı seçin: *Koşul yok: eylemler tetikleyici her çalıştığında yürütülür.* Ondan sonra bir **Aksi halde eğer** eklemek onu yeniden bir **Eğer**'e çevirir.

Tek bir eylemi de bir koşula bağlayabilirsiniz. O adımda **Yalnızca şu durumda…**'ya dokunun ve ona kendi koşulunu verin. Koşul yoksa adım her zaman çalışır.

## Ne zaman çalışabilir {#when-it-may-run}

- **Çalıştırmalar arası bekleme süresi**, bir kuralın çok erken yeniden çalışmasını önler. 10 dk ile başlar.
- **Yalnızca şu saatler arasında çalıştır**, kuralı bir zaman aralığıyla sınırlar, örneğin yalnızca gündüz.
- **Canlı değerlere karşı test et**, hiçbir şey yapmadan kuralı akvaryumunuzun şu anki ölçümlerine göre kontrol eder. Neyin *çalışacağını* ya da neden hiçbir şeyin çalışmayacağını söyler.

## Bir kural neler yapabilir {#actions}

**Cora Assistant'ı bir otomasyondan nasıl başlatırım?** Kurala ya da sahneye **Cora Assistant'ı başlat** eylemini ekleyin: Cora Max'inizde bir sesli oturum başlatır.

Ekipman gerektiren bir eylem, akvaryumlarınızdan birinde o ekipman varsa görünür. Siz cihazı seçersiniz, Cora akvaryumu ondan alır. Tek bir sahne ya da otomasyon birkaç akvaryumun cihazlarını kullanabilir. Seçilecek şey bir cihaz değilse, örneğin bir besleme döngüsü ya da bakım görevi, ve birden fazla akvaryum uyuyorsa Cora **Akvaryum** sorar.

| Eylem | Ne yapar |
|---|---|
| **Apex ekipmanını kontrol et** | Bir prizi açar ya da kapatır |
| **Bir Apex besleme döngüsünü başlat veya bitir** | **Besleme döngüsünü başlat** ya da **Besleme döngüsünü şimdi bitir**. Besleme zamanlayıcısını Apex çalıştırır ve kendiliğinden devam eder |
| **Bir Trident testi başlat** | Bir test başlatır. Her çalışma reaktif kullanır |
| **Bir DŌS kafasıyla dozla** | Bir DŌS kafasında ölçülü bir doz çalıştırır, programını duraklatır ya da sürdürür veya kap hacmini ayarlar |
| **Bir Red Sea ekipmanını kontrol et** | Bir ReefBeat ünitesini yönetir. Aşağıdaki listeye bakın |
| **Bir Jecod pompasını veya dalga pompasını kontrol et** | Bir Jecod pompasının akışını, dalga modunu ya da gücünü ayarlar ya da **Besleme için duraklat**. Besleme bittiğinde akvaryumdaki Cora Max pompayı eski haline getirir. Yalnızca Bluetooth ile konuşan bir pompa kullanılamaz: *Yalnızca Bluetooth: Cora otomasyonlardan ona ulaşamaz* |
| **AquaWiz'i şimdi oku** | AquaWiz KH Kontrolörü'nden yeni bir ölçüm ister. AquaWiz başına en fazla 15 dakikada bir. Daha erken çalışan bir kural okumayı atlar |
| **Cora Assistant'ı başlat** | Bu akvaryumdaki her Cora Max'te ya da birinde sesli oturum başlatır. Yalnızca Cora Max'i olan bir akvaryumda sunulur. Cora Max onu yalnızca istek 2 dakikadan eski değilse başlatır |
| **Bir Meross prizini kontrol et** | Bir Meross uzatma prizinin prizini **Açık** ya da **Kapalı** yapar. Otomatik modu yoktur |
| **Bir Hydor dalga pompasını kontrol et** | Bir Hydor pompasının modunu ve akışını ayarlar, onu kapatır, kayıtlı programını çalıştırır ya da besleme için duraklatır. Bkz. [Hydor](/help/mobile-hydor#automations) |
| **Bir EcoTech, GNC veya ATI cihazını kontrol et** | Bir Radion'un yoğunluğunu ya da sahnesini ayarlar veya **Ay ışığını aç ya da kapat**. Bir Versa'dan dozaj yapar, **kap yeniden dolduruldu** işaretler (kalan miktarı dolu kaba ayarlar ve dozaj yapmaz, bu yüzden yeniden doldurduğunuz gün kullanın) ya da **kap boyutunu ayarlar**. Herhangi birini zamanlamasına döndürür. Bir GNC ışığı için: **Fırtına başlat** (1 ile 60 dakika arası) ya da **Fırtınayı durdur**. Bir ATI Straton X ışığı için adımda ışığı seçin: yerleşik veya kaydedilmiş bir zamanlamaya geçin, **Kısık**, **Fotoğraf** ya da **Balık** modunu 1 ile 60 dakika arasında başlatın veya bitirin, parlaklığı zamanlamanın yüzdesi olarak ayarlayın ya da **Saatini ayarla**. Bkz. [ATI Straton X ışıkları](/help/mobile-straton#automations-voice-activity) |
| **Bana bildirim gönder** | Kendi **Başlık** ve **Mesaj**'ınızla kendinize bir bildirim gönderir |
| **Sonraki adımdan önce bekle** | Devam etmeden önce duraklar |
| **Bir sahne çalıştır** | Bu kuralın içinden bir sahne çalıştırır |
| **Bir otomasyonu veya sahneyi aç ya da kapat** | Başka bir kuralı ya da sahneyi açar ya da kapatır |
| **Bir bakım görevi oluştur** | Akvaryumun [bakım](/help/mobile-maintenance) listesine bir iş koyar, örneğin pH bir değerin altına düştüğünde CO2 yıkayıcı medyasını değiştirmek |

**Bir Red Sea adımı neler yapabilir.** Yalnızca akvaryumunuzdaki cihazların sahip olduğu seçenekler listelenir:

- **ReefDose:** **şimdi dozla**, **günlük dozu ayarla**, **zamanlama aç/kapat**, **şişe hacmini ayarla**, **kafayı sıfırla** (bir kural bunu en fazla 30 dakikada bir yapar).
- **ReefRun:** **pompa aç/kapat**, **pompa hızını ayarla** (%5 ile %100), **sensör kontrolü**, **aşırı köpük ve dolu kap**, **arızadan sonra pompayı sıfırla** ve **acil durdurmayı kaldır** (bu pompayı yeniden başlatır ve bir kural bunu en fazla 30 dakikada bir yapar).
- **ReefMat:** **ruloyu ilerlet**, **otomatik ilerletme**, **sıkışmadan sonra devam et**, **sensör temizlendi**, **zamanlanmış ilerletme**. Bir kural ReefMat'i en fazla 30 dakikada bir devam ettirir.
- **ReefATO+:** **ATO: manuel dolum başlat**, **dolumu durdur**, **otomatik dolum**, **depo hacmini ayarla**, **arızayı temizle / sürdür** ve **belirli bir süre doldur** (1 ile 60 saniye, süre dolunca Cora Max pompayı durdurur).




:::warning Bir doz geri alınamaz ve sınırlıdır
Bir dozu akvaryumdan geri çıkaramazsınız. Bir kural yalnızca bir Cora Max'te **Dozajlamak için ölç** ile ölçülmüş bir kafadan dozaj yapabilir. Doz akvaryumdaki bir Cora Max'te çalışır. Her kafanın kurallar, sahneler ve Cora Assistant için kendi günlük sınırı vardır: bir Neptune DŌS kafasında **Otomasyonlar ve Asistan için günlük sınır** (kafanın ayarlarında değiştirmezseniz günde 10 mL) ve bir ReefDose kafasında **En yüksek günlük doz**. Oluşturucu adımı eklerken sınırı gösterir ve sınırı aşacak bir adım çalışırken reddedilir. Onaylayacak kimse yoktur.
:::

:::note Bakım görevi oluştur ne yapar
Akvaryumu seçin, sonra **Mevcut görev** (var olan bir görevin zamanı şimdiye çekilir) ya da **Yeni görev** (ona bir **Görev adı** verin). Yeni bir görev tek seferliktir, zamanı hemen gelir ve kural, görev açık kaldığı sürece onu yeniden oluşturmaz. Tek bir bildirim alırsınız ve tek seferlik görev, onu tamamladığınızda listeden çıkar.
:::

:::note Bekleme kısadır
**Sonraki adımdan önce bekle** en fazla 60 saniye duraklar ve bir dal toplamda 60 saniye bekleyebilir. Duraklamadan sonra bir sonraki adım taze ölçümleri görür. Su değişimi sırasında ana pompanın 30 dakika kapalı kalması gibi daha uzun bir bekleme için **Süre** ayarlı bir sahne kullanın (aşağıda).
:::


## Sahneler {#scenes}

Sahne, "Su değişimi", "Fotoğraf modu" ya da "Gece" gibi adı olan bir eylem grubudur. **Sahneler** sayfasını açın ve **Yeni sahne**'ye dokunun. Bir sahnenin tetikleyicisi yoktur. Onu listedeki **Şimdi çalıştır** ile, bir kuralın içinden **Bir sahne çalıştır** ile ya da **Günün belirli bir saatinde** içeren bir kural aracılığıyla bir zaman çizelgesine göre çalıştırırsınız.

**Süre**, bir sahnenin ne kadar süreceğini ayarlar: birkaç dakika ya da saat ya da **Ben değiştirene kadar**. Süre dolduğunda Cora sahnenin prizlerini eski hallerine getirir. Diğer ekipman sahnenin bıraktığı gibi kalır. Süreli bir sahne çalışırken liste bir geri sayım ve onu erken bitiren bir **Durdur** düğmesi gösterir.

Bir sahne ısıtıcı, soğutucu, ana pompa ya da su tamamlama gibi önemli bir prizi değiştiriyorsa Cora onu çalıştırmadan önce sorar ve o adımları listeler. Bunu sahnedeki **Çalıştırmadan önce sor** ile kapatabilirsiniz.

Bir sahne başka bir sahneyi 3 seviye derinliğe kadar çağırabilir. Cora kendini çağıran bir sahneyi çalıştırmaz, çünkü döngüye girip akvaryum üzerinde işlem yapmaya devam edebilir.

Bir sahne çalıştıktan sonra, başarısız olan ya da çalışmayan her şey dahil, adım adım ne olduğunu görürsünüz.

### Besleme için her şeyi duraklatma {#pause-for-feeding}

**Yem verirken her şeyi nasıl duraklatırım?** İki sahne oluşturun ve onları beslemeye bağlayın.

1. Beslemenin başlangıcı için bir sahne oluşturun. **Süre**'yi genelde ihtiyaç duyduğunuzdan birkaç dakika uzun ayarlayın.
2. Adımları ekleyin: pompalarınızı beslemeye alın, skimmer'ı ve çalışmasını istemediğiniz diğer prizleri **Kapalı** yapın, Apex'iniz varsa bir Apex besleme döngüsü başlatın.
3. **Besle menüsünde göster** altında **Beslemeyi başlat**'ı seçin.
4. Her şeyi geri açan ikinci bir sahne oluşturun ve onun için **Beslemeyi bitir**'i seçin.
5. Panoda **Besle**'ye, ardından başlangıç sahnenize dokunun. İşiniz bitince bitiş sahnenize dokunun.

Bir sahne bir ReefRun duraklamasını (pompa kapalı ve açık) ve bir Apex besleme döngüsünü başlatıp bitirebilir. Aynısını EcoTech ve Hydor için de yapabilir. Jecod beslemesi ayarlanan süre dolunca kendiliğinden biter.

:::warning Ana pompayı ve ısıtıcıyı yeniden açın
**Beslemeyi başlat** ana pompayı ya da ısıtıcıyı kapatıyorsa **Beslemeyi bitir** onları yeniden açmalıdır. Bir Apex prizini yeniden **Otomatik** konumuna alın. **Beslemeyi başlat** sahnesinde **Süre**'yi de ayarlayın: süre dolunca Cora prizleri kendiliğinden eski haline getirir. Diğer ekipman sahnenin bıraktığı gibi kalır, bu yüzden onu yine **Beslemeyi bitir**'in yeniden başlatması gerekir.
:::

## Cora Max'te yapılan sahneler ve otomasyonlar {#scenes-on-cora-max}

Sahneleri ve otomasyonları bir Cora Max'te de oluşturup düzenleyebilirsiniz. Cora Max'te **Ayarlar → Sahneler** sahne listesi, **Ayarlar → Otomasyonlar** ise otomasyon listesidir; her birinin bir anahtarı, bir düzenleyicisi ve bir **Çalışma geçmişi** vardır. Telefonunuzdakiyle aynı sahneler ve otomasyonlardır, hesapta paylaşılır. Eski bir Cora Max telefonda yapılmış bir sahneyi yine de çalıştırabilir. Ancak cihazda düzenleme daha yenidir, bu yüzden eski bir Cora Max bir sahneyi değiştirmenize izin vermeden gösterebilir. Onun yerine telefondan düzenleyin. Ayrıntılar [Cora Max'te sahneler](/help/max-automation) ve [Cora Max'te otomasyonlar](/help/max-rules) sayfalarında.

## Bir kuralı kapatma {#turning-a-rule-off}

Her kuralın bir etkinleştirme anahtarı vardır. Bir kuralı kapatmak ayarlarını saklar, bu da onu gelecek mevsim geri istediğinizde işe yarar.

## Bir kuralın ne yaptığını görme {#seeing-what-a-rule-did}

Bir kuralın yaptığı her eylem, nedeni olarak **Otomasyon kuralı** ile kaydedilir. Onu [Etkinlik günlüğü](/help/mobile-activity) içinde bulursunuz. Cora Max'te her otomasyonun **Çalışma geçmişi** çalışmalarını ve kaç adımın başarılı, başarısız olduğunu ya da atlandığını listeler. Bkz. [Cora Max'te otomasyonlar](/help/max-rules#run-history).

Başarısız olan ya da bekleyecek olan bir adım beklemede kalmaz. Hemen süresi dolar, çalıştırma başarısız olarak kaydedilir ve otomasyonun adını, adımı ve nedenini söyleyen bir bildirim alırsınız. Örneğin cihazı çevrimdışıysa, onu yürütecek bir Cora Max yoksa, cihaz reddederse ya da yanıt vermezse veya bir ısıtıcı ya da soğutucu az önce açılıp kapatıldıysa adım başarısız olur. Kaldırılmış bir akvaryumdaki bir adım için bildirim gelmez.
