---
title: Cora Max'te otomasyonlar
description: Cora Max'te Ayarlar, Otomasyonlar altında otomasyon oluşturun, açın, düzenleyin ve silin: tetikleyiciler, koşullar, Eğer ve Her zaman dalları, adımlar, Çalışma geçmişi.
section: Cora Max
reviewed: 2026-12-22
order: 12
group: Alerts and automation
twin: mobile-automation
---

**Otomasyon**, Cora'nın sizin için çalıştırdığı bir kuraldır: *bu olduğunda şunu kontrol et, sonra bunu yap.* Otomasyonları telefonunuzda olduğu gibi Cora Max'te de oluşturup düzenleyebilirsiniz. Bunlar aynı otomasyonlardır, hesabınızda paylaşılır: Cora Max'te yaptığınız biri Cora Mobile'da görünür, tersi de öyle.

Otomasyonlar sahnelerle aynı şey değildir. Sahne, istediğinizde ya da bir zaman çizelgesiyle çalıştırdığınız kayıtlı bir eylem setidir ve tetikleyicisi yoktur. Otomasyonun tetikleyicileri vardır ve adımlarından biri olarak bir sahne çalıştırabilir. Sahneler [Cora Max'te sahneler](/help/max-automation) sayfasında. Telefon sayfası ikisini de kapsar: [Otomasyonlar ve sahneler](/help/mobile-automation).

:::warning Kurallar gerçek ekipman üzerinde çalışır
Bir otomasyon bir pompayı açıp kapatıyorsa, kimse ekrana bakmıyor olsa bile pompa açılıp kapanır. Her seferinde bir otomasyon oluşturun ve bir sonrakini eklemeden önce **Çalışma geçmişi**'nde ne yaptığını kontrol edin.
:::

## Nerede bulunur {#where-to-find-them}

**Ayarlar**'ı açın ve **Otomasyonlar** kutucuğuna dokunun. Yanındaki **Sahneler** kutucuğu sahnelerin ayrı listesidir.

Liste, hesabınızdaki her akvaryumun her otomasyonunu gösterir. Birden fazla akvaryumunuz varsa her akvaryum için bir filtre çipi ve ayrıca **Tüm akvaryumlar** bulunur.

Her satırda şunlar görünür:

- otomasyonun adı
- ilk tetikleyicisinin tek satırlık özeti, başka tetikleyicileri varsa örneğin **+2 tane daha**
- zamanıyla **Son çalışma**, ya da **Henüz çalışmadı**
- onu açmadan açıp kapatan bir anahtar

Düzenlemek için bir satıra dokunun. Henüz hiçbiri yoksa liste *Henüz otomasyon yok. Bir otomasyon, tetikleyicilerinden biri gerçekleştiğinde adımlarını kendiliğinden çalıştırır.* der.

Bir tane oluşturmak için **Yeni otomasyon**'a dokunun. Birden fazla akvaryumunuz varsa ve hiçbir akvaryum filtresi seçili değilse Cora Max önce **Adımlar hangi akvaryum için?** diye sorar. Bir cihaz adımı yine o cihazın kendi akvaryumunu izler, yani bu Cora Max'teki her akvaryumun cihazlarını kullanabilirsiniz.

## Otomasyon oluşturma {#building}

Düzenleyicinin başlığı **Yeni otomasyon**, var olan biri için **Otomasyonu Düzenle**'dir. Yukarıdan aşağıya şunlar vardır:

1. **Ad.** Ad alanına (**Bu otomasyona bir ad verin**) dokunun ve bir ad yazın. Zorunludur.
2. **Açık.** Bir anahtar. Otomasyonu çalıştırmadan saklamak için kapatın.
3. **Ne zaman.** Bir ya da daha fazla tetikleyici. *Bunlardan herhangi biri otomasyonu başlatır.* **Tetikleyici ekle**'ye dokunun.
4. **Eğer.** Koşulların ve adımların ilk bloğu. Altına başka bir blok eklemek için **Değilse ekle**'ye dokunun.
5. **Çalışmalar arası bekleme** ve **Etkin saatler**.

Altta **Kaydet**'e dokunun. Cora Max **Otomasyon kaydedildi.** der ve listeye döner. **İptal**, kaydetmeden çıkar. Bir şey eksikse Cora Max ne olduğunu söyler: *Otomasyona bir ad verin.*, *En az bir tetikleyici ekleyin.* ya da *En az bir adım ekleyin.*

## Bir otomasyonu ne uyandırabilir {#triggers}

**Tetikleyici ekle**'ye dokunun. Bir **Tür** seçin, alanlarını doldurun ve **Ekle**'ye dokunun. Birkaç tetikleyici ekleyebilirsiniz. Birden fazla akvaryumunuz varsa bir akvaryumu okuyan tetikleyici ayrıca **Akvaryum**'u sorar.

| Tetikleyici | Ne zaman çalışır |
|---|---|
| **Bir ölçüm değiştiğinde** | Bir **Ölçüm** belirlediğiniz bir değeri geçtiğinde. **Yön**'ü seçin: **Yükseliyor**, **Düşüyor** ya da **Her değişiklik** |
| **Bir uyarı tetiklendiğinde** | Bir uyarı **Tetiklendi**, **Temizlendi** ya da ikisinde de, **Ne zaman** içinde ayarlanır. Hangi uyarı olduğunu **Uyarı** içinde seçin, sonraki tablo gösteriyor |
| **Günün belirli bir saatinde** | Seçtiğiniz **Günler**'de (hiçbiri seçilmezse her gün) günün bir **Saat**'inde. Kendi saat diliminizde çalışır |
| **Bir Cora cihazı çevrimdışı veya çevrimiçi olduğunda** | Bir Cora cihazı (**Cihaz** içinde seçin) **Çevrimdışı** olduğunda, yeniden **Çevrimiçi** olduğunda ya da her iki durumda, **Ne zaman** içinde ayarlanır |
| **Bir priz açıldığında veya kapandığında** | Kim açıp kapatırsa kapatsın, bir priz durum değiştirir. **Priz**'i (bu Cora Max'teki tüm akvaryumlardan) ve **Değişiklik**'i seçin: **Açılır**, **Kapanır** ya da **Açılır veya kapanır** |
| **Bir besleme başladığında** | Akvaryumda bir besleme başladığında. **Besleme kaynağı**'nı seçin: **Herhangi bir besleme**, **Neptune Apex besleme döngüsü**, **Jecod pompa beslemesi** ya da **Cora'nın başlattığı bir besleme** (Cora Mobile'dan, bir otomasyondan ya da Cora Assistant'tan). Her beslemede bir pompayı ya da skimmer'ı kapatmak için kullanın |

**Bir priz açıldığında veya kapandığında**, Cora prizin değiştiğini gördüğünde çalışır, bu yüzden açma kapamayı biraz geriden izleyebilir. Açma kapama olmadan otomatik ile elle arasında geçen bir priz sayılmaz. İzlediği prizi kendisi açıp kapatan bir otomasyon, yeniden çalışabilmek için en az 2 dakika bekler. Seçilecek bir şey yoksa *İzlenecek priz henüz yok.* yazar.
Meross prizleri için de çalışır. Apex prizleri herkese açıktır.

:::tip Bir Cora cihazı düştüğünde haberiniz olsun
**Bir Cora cihazı çevrimdışı veya çevrimiçi olduğunda** ve **Bana bildirim gönder** adımını içeren bir otomasyon, ekipmanınızı okuyan Cora Max'in elektriği ya da Wi-Fi'si kesildiğinde size haber verir. Başka bir markanın ekipmanı için (Neptune Apex, Red Sea ve benzeri) **Bir uyarı tetiklendiğinde** ve ardından **Bir cihaz veri göndermeyi bırakır** seçeneğini kullanın.
:::

### Hangi uyarı {#which-alert}

**Bir uyarı tetiklendiğinde** ile **Uyarı** listesi şunları sunar:

| Seçenek | Neyi kapsar |
|---|---|
| **Herhangi bir uyarı** | Akvaryumdaki her uyarı |
| **Sızıntı** | Bir sızıntı uyarısı |
| **Eşik** | Sağlıklı aralığının dışındaki bir ölçüm |
| **Değişim hızı** | İzin verdiğinizden hızlı hareket eden bir ölçüm |
| **Bir cihaz veri göndermeyi bırakır** | Bir cihaz sustu. Cihaz türünü seçin, örneğin Neptune Apex, Red Sea ya da AquaWiz. Cora, [Uyarılar](/help/mobile-alerts#stopped-reporting) sayfasındaki aynı *veri göndermiyor* uyarısını kullanır, bu yüzden tetiklenmeden önceki bekleme kendi uyarı ayarınızdır |
| **Herhangi bir cihaz sorunu** | Sonraki listedeki sorunlardan herhangi biri |
| **Belirli bir cihaz sorunu** | Sonraki listeden seçtiğiniz tek bir sorun |
| **Tek bir ölçümle ilgili uyarı** | Seçtiğiniz tek bir ölçüm için uyarı |

Skimmer Gözcüsü iki seçenek daha ekler: **Skimmer kabı dolu** ve **Skimmer çıktısı değişti**. **Bir cihaz veri göndermeyi bırakır** için ayrıca EcoTech (ağ, ışık, dozajlayıcı), Kamera, Inkbird, Hydor, GNC ve ATI görürsünüz.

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

## Koşullar {#conditions}

Koşullar, bir bloğun adımlarının çalışıp çalışmayacağına karar verir. **Eğer** (ya da **Değilse ve**) altında **Koşul ekle**'ye dokunun, bir **Tür** seçin ve doldurun. Bir cihaz ya da priz için cihazın kendisini, bu Cora Max'teki tüm akvaryumlardan, her akvaryumun adı altında listelenenlerden seçersiniz. Bir akvaryum okunamazsa Cora Max *<akvaryum> kontrol edilemedi.* der ve **Tekrar dene**'yi gösterir.

| Koşul | Neyi kontrol eder |
|---|---|
| **Ölçüm bir değerin üstünde veya altında** | Bir **Ölçüm**, **Karşılaştırma** ve bir **Değer** ile |
| **Ölçüm bir aralığın içinde veya dışında** | Bir **Ölçüm**, bir **Min** ve bir **Maks**'a karşı. "Arasında" için **Aralığın içinde**'yi açın, "dışında" için kapatın. Min, Maks'tan düşük olmalıdır |
| **Uyarı etkin veya temizlenmiş** | Bir **Uyarı**'nın şu anda etkin olup olmadığı (**Etkin**) |
| **Apex prizi açık veya kapalı** | Bir Apex **Priz**'i, **Açık** ya da kapalı |
| **Bir Meross prizi açık veya kapalı** | O priz, açık ya da kapalı |
| **Cora cihazı çevrimiçi veya çevrimdışı** | Bir **Cihaz**, **Çevrimiçi** ya da çevrimdışı |
| **Cihaz çalışıyor, dolduruyor, besleme modunda, duraklatılmış veya bir modda** | Bir **Cihaz ve durum** seçin, sonra cihazın o durumda olup olmadığını. Durumlar **Çalışıyor**, **Dolduruyor**, **Besleme modu açık** ve **Duraklatıldı**, her birinin karşıtıyla birlikte. Yakın zamanda rapor vermemiş bir cihaz bilinmiyor sayılır ve koşul o zaman karşılanmaz. Akvaryumdaki hiçbir cihaz ne yaptığını bildirmiyorsa liste *Bu akvaryumdaki hiçbir cihaz henüz ne yaptığını bildirmiyor.* der |
| **Günün saati** | Bir aralık, **Başlangıç** ve **Bitiş**. İki saat farklı olmalıdır |

Bir bloğun birden fazla koşulu varsa nasıl birleşeceklerini seçin: **Bunların hepsi** ya da **Bunlardan biri**.

Bir cihaz durumu koşulu ayrıca zamanlı bir modda olan bir ATI Straton kontrolörünü (**Zamanlı bir modda**, ya da **Kısık modunda**, **Fotoğraf modunda** gibi) kapsar.

## Eğer, Değilse ve Her zaman {#branches}

Bir otomasyon farklı durumlarda farklı şeyler yapabilir. İlk bloğu **Eğer**'dir. Altına başka bir blok eklemek için **Değilse ekle**'ye dokunun. Cora koşulları sağlanan ilk bloğu çalıştırır, daha fazlasını değil.

- **Değilse ekle**, **Eğer**'in bir koşulu olana kadar soluktur: *Başka bir dal eklemeden önce Eğer dalına bir koşul ekleyin.*
- Son bloğun koşulu olmayabilir. Ona **Aksi halde** denir ve yukarıdaki hiçbir blok eşleşmediğinde çalışır. Yalnızca son blok koşulsuz olabilir: *Yalnızca son dal koşulsuz olabilir. Ona bir koşul ekleyin veya sonraki dalları kaldırın.*
- Bir bloğu kaldırmak için çöp kutusuna dokunun (**Bu dalı kaldır**). **Eğer** bloğu kaldırılamaz.
- Koşulu olan her blok en az bir adım ister: *Koşulu olan her dalın bir adıma ihtiyacı var. Bir adım ekleyin veya dalı kaldırın.*

### Her zaman {#anytime}

Bir otomasyonun yalnızca bir bloğu olduğunda **Eğer**, bir **Her zaman** çipi gösterir. Onu seçerseniz bloğun koşulu olmaz: *Adımlar tetikleyici her çalıştığında çalışır.* Blokta zaten koşullar varsa Cora Max önce **Bu dalın koşulları kaldırılsın mı?** diye sorar ve **Koşulları kaldır** düğmesi bunu onaylar. Normal bir **Eğer**'e dönmek için **Koşul ekle**'ye dokunun.

## Adımlar {#steps}

**Sonra** altında, otomasyonun ne yapacağını seçmek için **Adım Ekle**'ye dokunun. Bir adım tek bir şey yapar ve adımlar sırayla çalışır. Adımlar bir sahnedekilerle aynıdır ve yalnızca bu Cora Max'teki akvaryumlarınızda bulunan ekipman türleri sunulur. Hepsi [Cora Max'te sahneler](/help/max-automation#building-a-scene) sayfasında listelenir.

Her adımda:

- Oklar onu yukarı ya da aşağı taşır, çarpı onu kaldırır.
- Filtre simgesi **Yalnızca şu durumda**'dır. O tek adıma kendi koşulunu vermek için dokunun. Adım o zaman **Yalnızca şu durumda** ve koşulu gösterir. Koşul yoksa **Her zaman çalışır** yazar. Bir adımın **Yalnızca şu durumda** bölümünde önceki bir adımın nasıl geçtiğini de kontrol edebilirsiniz (**Önceki bir adımın sonucu**, **Başarılı**, **Başarısız** ya da **Atlandı** ile): "bunu dene, işe yaramadıysa onun yerine şunu yap".

Telefonunuzda yapılmış ve Cora Max'in düzenleyemediği bir adımda **Burada düzenlenemez** yazar. Yine de çalışır. Onu telefonunuzda düzenleyin.

:::warning Bir doz geri alınamaz ve sınırlıdır
Bir dozu akvaryumdan geri çıkaramazsınız. Her dozaj kafasının otomasyonlar, sahneler ve Cora Assistant için kendi günlük sınırı vardır: bir Neptune DŌS kafasında **Otomasyonlar ve Asistan için günlük sınır** (kafanın ayarlarında değiştirmezseniz günde 10 mL) ve bir ReefDose kafasında **En yüksek günlük doz**. Kafasının sınırını aşacak bir adım çalışırken reddedilir. Onaylayacak kimse yoktur, bu yüzden dozaj yapan bir otomasyon oluşturmadan önce sınırı kontrol edin.
:::

## Ne zaman çalışabilir {#when-it-may-run}

- **Çalışmalar arası bekleme**, bir otomasyonun çok erken yeniden çalışmasını önler. Ona dokunun ve çalışmalar arasındaki dakikayı girin, 0 ile 1440 arasında. 10 dakika ile başlar.
- **Etkin saatler**, onu bir zaman aralığıyla sınırlar, örneğin yalnızca gündüz. Ona dokunun, sonra başlangıcı ve bitişi seçin (**Başlangıç** ve **Bitiş**). Farklı olmalıdırlar. Varsayılan **Tüm gün**'dür. Yanındaki çarpı onu yeniden **Tüm gün**'e getirir.

Bekleme sırasında ya da etkin saatlerin dışında tetiklenen bir tetikleyici adımları çalıştırmaz. Çalışma geçmişi bunu *Çalışmadı: Cora durdurdu* olarak kaydeder.

## Çalışma geçmişi {#run-history}

Ne yaptığını görmek için bir otomasyonu açın ve üst çubuktaki saat simgesine dokunun (**Çalışma geçmişi**). Her çalışma şunları gösterir:

- başladığı zaman
- sonuç: **3 tamam, 0 başarısız, 1 atlandı** ya da hâlâ sürüyorsa **Şu anda çalışıyor**
- otomasyonun birden fazla bloğu varsa **2. dal** gibi bir ifade; hangi bloğun çalıştığını söyler
- atlanan bir adım için hangi adım olduğu ve nedeni (örneğin *koşulu karşılanmadı*)

Durdurulmuş bir çalışma **Çalışmadı: Cora durdurdu** gösterir. Henüz çalışma yoksa **Henüz çalışma yok.** yazar. Yüklenemezse **Çalışma geçmişi yüklenemedi.** ve **Tekrar dene** görürsünüz.

Başarısız olan ya da bekleyecek olan bir adım beklemede kalmaz. Hemen süresi dolar, çalıştırma başarısız olarak kaydedilir ve otomasyonun adını, adımı ve nedenini söyleyen bir bildirim alırsınız. Örneğin cihazı çevrimdışıysa, onu yürütecek bir Cora Max yoksa, cihaz reddederse ya da yanıt vermezse veya bir ısıtıcı ya da soğutucu az önce açılıp kapatıldıysa adım başarısız olur. Bir otomasyonun yaptığı her eylem, nedeni olarak **Otomasyon kuralı** ile [Etkinlik günlüğü](/help/max-activity) içinde kaydedilir.

## Bir otomasyonu kapatma ya da silme {#turning-off-or-deleting}

Birini duraklatmak için listedeki anahtarını ya da düzenleyicideki **Açık**'ı kapatın. Ayarları saklanır. Kaldırmak için onu açın ve çöp kutusuna dokunun (**Otomasyonu Sil**). Cora Max **Bu otomasyon silinsin mi?** diye sorar ve *Hiçbir yerde çalışmaz. Bu işlem geri alınamaz.* der.

## Otomasyonlar, sahneler ve çocuk kilidi {#scenes-and-child-lock}

- Bir otomasyon **Bir sahne çalıştır** adımıyla bir sahne çalıştırabilir ve **Bir otomasyonu veya sahneyi aç ya da kapat** ile başka bir otomasyonu ya da sahneyi açıp kapatabilir. Bir sahne de bu iki adımı içerebilir. Cora kendini çağıran bir sahneyi çalıştırmaz.
- [Çocuk kilidi](/help/max-settings#child-lock) ekranı kilitlediğinde her dokunuş yok sayılır, bu yüzden diğer tüm kontroller gibi ondan bir otomasyonu açamaz, değiştiremez ya da açıp kapatamazsınız. Önce kilidi açın. Ekran kilitliyken otomasyonlar çalışmaya devam eder.
