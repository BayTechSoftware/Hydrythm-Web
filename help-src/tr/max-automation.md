---
title: Cora Max'te sahneler
description: Cora Max'te sahneleri oluşturun, çalıştırın, düzenleyin ve silin: Ayarlar, Sahneler ya da panodaki bir sahne kutucuğundan, bir sahnenin içerebileceği her adım türüyle.
section: Cora Max
reviewed: 2026-12-23
order: 11
group: Alerts and automation
twin: mobile-automation
---

**Sahne**, birlikte çalışan kayıtlı bir ekipman eylemleri setidir. Ya belli bir süre ya da siz durdurana kadar çalışır. Cora Max'te sahne oluşturabilir, çalıştırabilir ve düzenleyebilirsiniz. Telefonunuzda ve Cora Max'te yapılan sahneler aynı sahnelerdir.

Bir sahnenin tetikleyicisi yoktur: onu ya siz çalıştırırsınız ya da bir otomasyon çalıştırır. "Bu olduğunda şunu yap" türü kural bir **otomasyondur** ve bunları Cora Max'te de oluşturabilirsiniz. Onlar [Cora Max'te otomasyonlar](/help/max-rules) sayfasında. Telefon sayfası ikisini de kapsar: [Otomasyonlar ve sahneler](/help/mobile-automation).

![Cora Max'te sahne listesi, her akvaryum için bir filtre çipi ve Yeni sahne düğmesiyle](img/max-automation.webp "Akvaryuma göre süzülmüş sahne listesi. Henüz sahne yoksa bunu söyler ve Yeni sahne'yi önerir.")

## Sahneler nerede {#where-to-find-scenes}

**Ayarlar → Sahneler**, tüm akvaryumlarınızın tüm sahnelerinin listesini açar. Birden fazla akvaryumunuz varsa her biri için bir filtre çipi ve ayrıca **Tüm akvaryumlar** çipi bulunur. Yanında **Otomasyonlar** kutucuğu vardır; o sahnelerin değil, otomasyonların listesidir.

Düzenlemek için bir sahneye, yeni bir sahne oluşturmak için **Yeni sahne**'ye dokunun. Birden fazla akvaryumunuz varsa ve hiçbir filtre seçili değilse Cora Max **Bu sahne hangi akvaryum için?** diye sorar.

## Sahne oluşturma {#building-a-scene}

**Cora Assistant'ı bir otomasyondan nasıl başlatırım?** Sahneye ya da otomasyona **Cora Assistant'ı başlat** adımını ekleyin: Cora Max'inizde bir sesli oturum başlatır.

![Cora Max'te boş bir Yeni sahne formu](img/max-scene-builder.webp "Yeni bir sahne: ad, Kalıcı ya da Süreli, Çalıştırmadan önce sor, ardından Adım Ekle.")

1. Bir **Sahne adı** yazın.
2. **Adım Ekle**'ye dokunun ve adımın ne yapacağını seçin. Bu Cora Max'teki herhangi bir akvaryumda bulunan ekipman türlerini görürsünüz. Cihaz adımında cihazı, her akvaryumun adı altında listelenen bütün bu akvaryumlardan seçersiniz, böylece tek bir sahne birkaç akvaryumu kullanabilir. Bir akvaryum okunamazsa Cora Max *<akvaryum> kontrol edilemedi.* der ve **Tekrar dene**'yi gösterir. Adım türleri şunlardır:
   - **Apex ekipmanını kontrol et**: bir Neptune Apex prizini **AÇIK**, **KAPALI** ya da **OTOMATİK** konumuna alır.
   - **Bir Red Sea ekipmanını kontrol et**: bir **Red Sea cihazı** seçin ve ne **Yap**acağını belirleyin. Aşağıdaki listeye bakın.
   - **Bir Jecod pompasını veya dalga pompasını kontrol et**: bir Jecod pompasının akışını, dalga modunu ya da frekansını ayarlar, açar ya da kapatır veya **Besleme için duraklat**. Besleme bittiğinde akvaryumdaki Cora Max pompayı eski haline getirir. Yalnızca Bluetooth ile konuşan bir pompa sahne ya da otomasyonda kullanılamaz.
   - **Bir Apex besleme döngüsünü başlat veya bitir**: **Döngü**'yü seçin (Besleme A, B ve benzeri) ve **Besleme döngüsünü başlat** ya da **Besleme döngüsünü şimdi bitir**. Besleme zamanlayıcısını Apex çalıştırır ve kendiliğinden devam eder.
   - **Bir Trident testi başlat**: alkalinite, birleşik ya da besinler. Her çalıştırma reaktif harcar.
   - **Bir DŌS kafasıyla dozla**: **DŌS kafası**'nı seçin ve **Ne yapılsın**: **Şimdi dozla** (bir miktarla), **Kafanın programını duraklat**, **Kafanın programını sürdür** ya da **Kap hacmini ayarla** (kaptaki hacim şu an ve isteğe bağlı olarak kap boyutu).
   - **Sonraki adımdan önce bekle**: en fazla 60 saniye duraklar. Bir sahne toplamda 60 saniye bekleyebilir.
   - **Bana bildirim gönder**: size bir bildirim, isteğe bağlı **Başlık** ve **Mesaj** ile.
   - **Cora Assistant'ı başlat**: **Bu akvaryumdaki her Cora Max**'te ya da **Bu Cora Max**'te bir sesli oturum başlatır. Yalnızca Cora Max'i olan bir akvaryumda sunulur ve Cora Max onu yalnızca istek 2 dakikadan eski değilse başlatır.
   - **AquaWiz'i şimdi oku**: AquaWiz KH Kontrolörü'nden yeni bir ölçüm ister, sayfasındaki **Şimdi oku** ile aynı. AquaWiz başına en fazla 15 dakikada bir okur. Daha erken çalışan bir sahne ya da otomasyon okumayı atlar.
   - **Bir sahne çalıştır**: bu sahnenin içinden başka bir sahne çalıştırır.
   - **Bir otomasyonu veya sahneyi aç ya da kapat**: başka bir otomasyonu ya da sahneyi açar veya kapatır.
   - **Bir bakım görevi oluştur**: akvaryumun bakım listesine bir iş koyar. Ona bir **Görev adı** verin ya da var olan bir görevin zamanını getirin.
   - **Bir Meross prizini kontrol et**: **Priz**'i seçin ve **Aç** ya da **Kapat** olarak ayarlayın. Otomatik modu yoktur.
   - **Bir Hydor dalga pompasını kontrol et**: bir mod ve akış ayarlamak, kapatmak, kayıtlı programı çalıştırmak ya da besleme için duraklatmak.
   - **Bir EcoTech cihazını kontrol et**: bir Radion'un yoğunluğu ya da sahnesi, **Radion: ay ışığını aç ya da kapat**, bir Versa dozu, **Versa: kap yeniden dolduruldu** (kalan miktarı dolu kaba ayarlar ve dozaj yapmaz, bu yüzden yeniden doldurduğunuz gün kullanın), **Versa: kap boyutunu ayarla** ya da zamanlamaya dönüş.
   - **Bir GNC ışığını kontrol et**: **GNC: fırtına başlat** (1 ile 60 dakika arası) ya da **GNC: fırtınayı durdur**.
   - **Bir ATI Straton X ışığını kontrol et**: ışığı seçin, sonra **ATI: Kısık, Fotoğraf veya Balık başlat** (1 ile 60 dakika arası), **ATI: zamanlamasına dön**, **ATI: bir zamanlama kullan** (yerleşik veya kaydedilmiş bir tane), **ATI: parlaklığı ayarla** ya da **ATI: saatini ayarla** (Cora Max ışığı kendi saatine ve saat dilimine ayarlar).
3. Başka adımları da aynı şekilde ekleyin. Sıralarını değiştirebilir ya da kaldırabilirsiniz. Bu ekranın düzenleyemediği bir adımda **Burada düzenlenemez** yazar. Onu telefonunuzda düzenleyin.
4. Ne kadar çalışacağını seçin. **Süreli**, **Süre (dakika)** alanına girdiğiniz dakika kadar çalışır, 1 ile 1440 arasında. **Kalıcı**, siz durdurana kadar çalışır. Süreli bir sahne bittiğinde Cora prizlerini eski hallerine getirir. *Sonunda yalnızca priz adımları eski haline döner.*
5. Sahnenin ikinci kez bakılması gereken hiçbir şeye dokunmadığından emin değilseniz **Çalıştırmadan önce sor**'u açık bırakın.
6. **Kaydet**'e dokunun.

**Bir Red Sea adımı neler yapabilir.** Yalnızca akvaryumunuzdaki cihazların sahip olduğu seçenekler listelenir:

- **ReefDose:** **şimdi dozla**, **günlük dozu ayarla**, **zamanlama aç/kapat**, **şişe hacmini ayarla**, **kafayı sıfırla** (bir kural bunu en fazla 30 dakikada bir yapar).
- **ReefRun:** **pompa aç/kapat**, **pompa hızını ayarla** (%5 ile %100), **sensör kontrolü**, **aşırı köpük ve dolu kap**, **arızadan sonra pompayı sıfırla** ve **acil durdurmayı kaldır** (bu pompayı yeniden başlatır ve bir kural bunu en fazla 30 dakikada bir yapar).
- **ReefMat:** **ruloyu ilerlet**, **otomatik ilerletme**, **sıkışmadan sonra devam et**, **sensör temizlendi**, **zamanlanmış ilerletme**. Bir kural ReefMat'i en fazla 30 dakikada bir devam ettirir.
- **ReefATO+:** **ATO: manuel dolum başlat**, **dolumu durdur**, **otomatik dolum**, **depo hacmini ayarla**, **arızayı temizle / sürdür** ve **belirli bir süre doldur** (1 ile 60 saniye, süre dolunca Cora Max pompayı durdurur).


:::note Sahnede dozaj
Bir Neptune DŌS kafası bir sahne adımıdır: **Bir DŌS kafasıyla dozla**'yı kullanın. **ReefDose: şimdi dozla** adımı da öyledir ve kendi **Doz başına maks (mL)** alanı vardır. 10 mL için boş bırakın. Bu sınırın üstündeki bir doz reddedilir, asla küçültülmez.

Her dozaj kafasının ayrıca sahneler, otomasyonlar ve Cora Assistant için kendi günlük sınırı vardır ve sahne çalışırken uygulanır: bir DŌS kafasında **Otomasyonlar ve Asistan için günlük sınır** (kafanın ayarlarında değiştirmezseniz günde 10 mL) ve bir ReefDose kafasında **En yüksek günlük doz**. Kafasının sınırını aşacak bir adım reddedilir. Dozaj yapan her sahnede **Çalıştırmadan önce sor**'u açık tutun.
:::


### Besleme için her şeyi duraklatma {#pause-for-feeding}

**Yem verirken her şeyi nasıl duraklatırım?** İki sahne oluşturun ve onları beslemeye bağlayın.

1. Beslemenin başlangıcı için bir sahne oluşturun. Onu **Süreli** yapın ve süreyi genelde ihtiyaç duyduğunuzdan birkaç dakika uzun tutun.
2. Adımları ekleyin: pompalarınızı beslemeye alın, skimmer'ı ve çalışmasını istemediğiniz diğer prizleri **Kapalı** yapın, Apex'iniz varsa bir Apex besleme döngüsü başlatın.
3. **Besleme menüsünde göster** altında **Beslemeyi başlat**'ı seçin.
4. Her şeyi geri açan ikinci bir sahne oluşturun ve onun için **Beslemeyi bitir**'i seçin.
5. Panoda yukarı kaydırın ve başlangıç sahnenize dokunun. İşiniz bitince bitiş sahnenize dokunun.

Bir sahne bir ReefRun duraklamasını (pompa kapalı ve açık) ve bir Apex besleme döngüsünü başlatıp bitirebilir. Aynısını EcoTech ve Hydor için de yapabilir. Jecod beslemesi ayarlanan süre dolunca kendiliğinden biter.

:::warning Ana pompayı ve ısıtıcıyı yeniden açın
**Beslemeyi başlat** ana pompayı ya da ısıtıcıyı kapatıyorsa **Beslemeyi bitir** onları yeniden açmalıdır. Bir Apex prizini yeniden **Otomatik** konumuna alın. **Beslemeyi başlat** sahnesini **Süreli** olarak bırakın: süre dolunca Cora prizleri kendiliğinden eski haline getirir. Diğer ekipman sahnenin bıraktığı gibi kalır, bu yüzden onu yine **Beslemeyi bitir**'in yeniden başlatması gerekir.
:::

## Sahne çalıştırma {#running-a-scene}

Sahneler panoda kutucuk olarak görünür. Birini başlatmak için **Çalıştır**'a dokunun.

Sahne çalışmadan önce soruyorsa Cora Max önce ne yapacağını her adım için bir satırda listeler. Okuyun, sonra çalıştırın ya da iptal edin.

Süreli bir sahne çalışırken kutucuğu bitişe kadar geri sayar ve erken bitirmek isterseniz **Durdur**'u gösterir. Kalıcı bir sahnenin kutucuğu, siz **Durdur**'a dokunana kadar onu çalışıyor olarak gösterir. Bir sahne bittiğinde ya da onu durdurduğunuzda, Cora ekipmanı eski haline getirirken kutucukta **Geri yükleniyor…** yazar.

Bir sahneyi çalıştırmak ya da durdurmak, diğer her komut gibi Cora Cloud üzerinden gider. Sonucu [Etkinlik günlüğü](/help/max-activity) içinde bulursunuz.

Bir sahneyi sesle de çalıştırabilirsiniz: *"Su değişimi sahnesini çalıştır."* Çocuk kilidi bunu da diğer tüm kontroller gibi engeller. Aksi halde kutucuğu, **Ayarlar → Sahneler**'i ya da telefonunuzu kullanın.

Bir sahne çalışmıyor ya da durmuyorsa [Sorun giderme](/help/troubleshooting) sayfasına göz atın.

:::note Çocuk kilidi sahneleri de kapsar
[Çocuk kilidi](/help/max-settings#child-lock) ekranı kilitlediğinde, diğer tüm kontroller gibi bir sahneyi de buradan çalıştıramaz, durduramaz ya da düzenleyemezsiniz.
:::

Başarısız olan ya da bekleyecek olan bir adım beklemede kalmaz. Hemen süresi dolar, çalıştırma başarısız olarak kaydedilir ve otomasyonun adını, adımı ve nedenini söyleyen bir bildirim alırsınız. Örneğin cihazı çevrimdışıysa, onu yürütecek bir Cora Max yoksa, cihaz reddederse ya da yanıt vermezse veya bir ısıtıcı ya da soğutucu az önce açılıp kapatıldıysa adım başarısız olur. Kaldırılmış bir akvaryumdaki bir adım için bildirim gelmez.

## Sahneyi düzenleme ya da silme {#editing-or-deleting-a-scene}

Bir sahneyi değiştirmek için onu **Ayarlar → Sahneler** içinden açın ya da panodaki kutucuğuna uzun basın. İstediğinizi değiştirin ve **Kaydet**'e dokunun. Kaldırmak için **Sahneyi Sil**'e dokunun. Bu işlem geri alınamaz.

:::note Eski bir Cora Max sahneyi çalıştırabilir ama düzenleyemez
Eski Cora Max sürümleri her sahneyi yine gösterir ve çalıştırır ama hiçbirini değiştiremez. Cora Max'i güncelleyin ([Güncellemeler ve kurtarma](/help/max-updates)) ya da sahneyi telefonunuzda düzenleyin.
:::
