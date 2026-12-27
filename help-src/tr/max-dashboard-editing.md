---
title: Cora Max panosunu düzenleme
description: Cora Max panosunda kutucuk ekleyin, taşıyın ve kaldırın, bir ızgara seçin, şablonları ya da Yapay zeka ile tasarla'yı kullanın ve düzenleri kaydedin.
section: Cora Max
reviewed: 2026-11-29
order: 4
group: Your dashboard
twin: mobile-dashboard-editing
---

Bu sayfa bir Cora Max panosundaki kutucukları nasıl düzenleyeceğinizi gösterir. Pano **sabit bir ızgara** kullanır: ekran kaymaz, bu yüzden her kutucuğun tek ekrana sığması gerekir. Telefon panosundan temel farkı budur.

Düzenleyiciyi **akvaryum menüsünden** açın: üst çubukta akvaryum adına, ardından **Pano düzeni**'ne dokunun. Aynı ekran **Ayarlar → [akvaryumunuz] → Pano düzeni** altında da var.

![Cora Max'te pano düzenleyicisi](img/max-dashboard-editor.webp "Üstte ızgara boyutları, ardından kutucuklar. Bu bir düzen ekranıdır, bu yüzden her kutucuk ölçüm yerine türünü ve kaynağını gösterir. Kaydet'e basana kadar hiçbir şey kaydedilmez.")

:::tip Telefonunuzdan da düzenleyebilirsiniz
Cora Mobile'da **Cihazlar** sekmesini açın, Cora Max'inize, ardından akvaryumun kartındaki **Pano düzeni**'ne dokunun. Bu, kutucukları bir duvar ekranında elle yerleştirmekten daha hızlıdır ve sonuç kaydettiğiniz anda Cora Max'te görünür.
:::

## Izgara seçme {#choosing-a-grid}

Önce ızgara boyutunu seçin. Onu sonradan değiştirmek tüm kutucukların yerini değiştirir.

| Izgara | Kutucuk | Nasıl hissettirir |
|---|---|---|
| 2×2, 3×2, 3×3 | 4–9 | Büyük. Odanın öbür ucundan kolayca okunur. |
| 4×4, 5×3, 6×4 | 15–24 | Eksiksiz bir sistem için olağan seçim. |
| 6×5, 8×4, 8×5 | 30–40 | Yoğun. Bütün bir resif odası tek ekranda. |
| 9×5, 10×5 | 45–50 | Çok yoğun. En iyisi en büyük ekranlarda. |
| **Otomatik** | 32'ye kadar | Cora, eklediğiniz kutucuk sayısına uyan bir şekil seçer. |

Sabit bir ızgara hücre sayısı kadar kutucuk alır, 10×5'te 50'ye kadar. **Otomatik**'in kendi 32 kutucuk sınırı vardır. Bunun ötesinde yazı uzaktan okunamayacak kadar küçülür.

:::note Emin değil misiniz? Otomatik ile başlayın
İstediğiniz kutucukları ekleyin ve ızgarayı **Otomatik**'te bırakın. Cora onlara uyan bir şekil seçer. Beğenirseniz sonradan o sabit şekle geçebilirsiniz.
:::

:::warning Izgarayı değiştirmek yalnızca kutucuklar sığmadığında onları düşürür
Izgarayı değiştirdiğinizde Cora kutucukları konumlarına göre atmaz. Hâlâ geçerli bir hücresi olan kutucuklar yerinde kalır, geri kalanlar sırayla yeniden yerleştirilir. Kutucuk yalnızca yeni ızgarada **kutucuklarınızdan daha az hücre** varsa kaybolur ve Cora kaç tanesinin gittiğini söyler. 10×5'ten (50 hücre) 3×3'e (9) geçmek çoğunu kaybettirir.
:::

## Kutucuk ekleme ve yerleştirme {#adding-and-arranging}

1. **Bileşen ekle**'yi açmak için boş bir hücreye (**+** gösterir) dokunun.
2. **TÜR** altında kutucuğun türünü, ardından ne göstereceğini (bir ölçüm, bir priz, bir cihaz ya da bir sahne) seçin.
3. **BOYUT** altında ne kadar büyük olacağını seçin. Bir kutucuk bir ya da iki hücre genişliğinde ve bir ya da iki hücre yüksekliğinde olabilir. Bir Grafik'in ayrıca bir **ZAMAN ARALIĞI** vardır. Bir dozaj pompası kutucuğunda **Gün** ya da **Mililitre (mL)** olarak **Kalanı şu şekilde göster** bulunur.
4. **Ekle**'ye dokunun.

Telefonunuzda yeni eşlediğiniz bir parametre, **Bu ölçümü şu olarak göster** altında oluşturduğunuz bir **Yeni parametre** dahil, **Bileşen ekle** seçicisinde hemen görünür.

**Değer**, **Gösterge**, **Grafik** ya da **Durum** kutucuğunda, adın altındaki satır o ölçümü şu anda hangi cihazın beslediğini söyler, örneğin *Gösterge · Main Apex*. Cihaza verdiğiniz adı, hiç ad vermediyseniz markasını kullanır; hiçbir zaman seri numarası ya da kimlik göstermez. Henüz hiçbir şeyin bildirmediği bir ölçümde *Henüz veri yok* yazar. Ölçüm seçici ve kutucuğun ayarları kaynağı aynı şekilde adlandırır. Bir ölçümü hangi cihazın besleyeceğini değiştirmek için Cora Mobile'daki **Parametre Eşlemesi**'ni kullanın. Bkz. [Parametre Eşlemesi](/help/mobile-probes).

Hareketler düzenleyicinin üstünde listelenir: **düzenlemek için bir kutucuğa dokunun**, **taşımak için uzun basın** ve **kaldırmak için ✕**. **Tümünü temizle**, baştan başlayabilmeniz için ızgarayı boşaltır.

Kutucuk türleri şunlardır: Değer, Gösterge, Grafik, Durum, Priz, Sahne, ReefBeat, Apex modülü, Versa, Kamera ve Jecod. **Işık**, **Dalga pompası** ve **Pompa**, markası ne olursa olsun akvaryumdaki tüm ışıkları, dalga pompalarını ve pompaları listeler; her biri yalnızca akvaryumda böyle bir cihaz varsa görünür. Kutucukları [Widget rehberi](/help/mobile-widgets) sayfasında bulursunuz. **Sahne** kutucuğu yalnızca Cora Max'te vardır. Tek dokunuşla bir [sahne](/help/max-automation) çalıştırır.

Birden fazla kafası olan bir Versa tabanı, örneğin bir VX-4, tıpkı bir ReefDose kutucuğu gibi her kafayı gösteren tek bir kutucuk olabilir. Tabanın adını ve kafa sayısını taşıyan girişi seç, örneğin *Versa tabanı (4 kafa)*. Her kafa tek başına da sunulmaya devam eder.

GNC, ATI, EcoTech ve Hydor dahil ışıklar, dalga pompaları ve pompalar **Işık**, **Dalga pompası** ve **Pompa** altındadır.

### Meross priz kutucukları {#meross-tile}

Bir Meross prizini ızgaraya koymak için **Bileşen ekle** içinde **TÜR** altından **Meross**'u, sonra prizi seçin. **Priz** kutucuğunun listesinde Meross prizleri yoktur. Daha önce priz kutucuğu olarak eklenmiş bir priz Meross kutucuğu olarak görünür. Kutucuk prizin adını, **Açık** ya da **Kapalı** durumunu ve bir sonraki zamanlamasını gösterir. [Cora Max'te Meross uzatma prizleri](/help/max-meross#switching) sayfasına bakın.

## Besleme ve prizler {#outlets-feed}

Düzenleyicideki **Besleme ve prizler**, panonun altından yukarı kaydırdığınız panelde hangi prizlerin ve Apex besleme döngülerinin görüneceğini seçer. Kutucuk eklemez. Hiçbirini seçmezseniz panel hepsini listeler. Bir prizi ızgaranın kendisine koymak için bir **Priz** kutucuğu ekleyin. Ayrıntılar [Prizler ve kontroller](/help/max-controls) sayfasında.

Bir cihazı akvaryumdan çıkardığınızda kutucukları panodan kendiliğinden kalkar, telefonunuzda ve o akvaryumdaki her Cora Max'te. Cihazı gitmiş bir kutucuk **Bu cihaz artık bu akvaryumda değil** yazar ve hiçbir şey açmaz.

## Şablonlar {#templates}

**Şablonlar**, düzenleyicinin üstünde **Panolarım** ve **Yapay zeka ile tasarla**'nın yanında durur. Her planda açıktır ve hiçbir zaman yapay zeka kullanmaz, bu yüzden yapay zeka veri paylaşımı olmadan da çalışır.

Bu akvaryumun bildirdiklerinden ve bağladıklarından oluşturulan birkaç hazır düzen olan **Pano şablonları**'nı açar:

- **Genel bakış**: temel parametreler gösterge olarak ve ana cihazlarınızla, az sayıda büyük kutucuk
- **Ekipman**: önce her cihaz için bir kutucuk, ardından prizler ve temel parametreler
- **Parametreler**: önce grafikler ve ölçümler, cihazlar ve prizler en sonda
- **Kamera**: sol üstte büyük bir canlı görüntü ve yanında temel parametreler. Yalnızca akvaryumda bir kamera varsa görünür.

Her biri bir önizleme ve hangi ızgarada kaç kutucuğu olduğunu gösterir. **Bunu kullan**'a dokunun. Cora önce **Panonuz değiştirilsin mi?** diye sorar. Mevcut düzeninizi saklamak istiyorsanız **Önce mevcut olanı ön ayar olarak kaydet**'e, istemiyorsanız **Değiştir**'e dokunun. **Kaydet**'e basana kadar hiçbir şey kaydedilmez.

## Yapay zeka ile tasarla {#design-with-ai}

Düzenleyicide bir **Yapay zeka ile tasarla** düğmesi vardır. Ücretli bir planda ve deneme süresinde çalışır. Cora, bu akvaryumun bildirdiklerinden ve bağladıklarından komple bir düzen önerir ve hangi ızgarada kaç kutucuğu olduğunu gösterir. Onu düzenleyiciye koymak için **Bunu kullan**'a, başka bir öneri için **Tekrar dene**'ye dokunun. Her akvaryum için günde 5 tasarım yapabilirsiniz.

Bir yapay zeka tasarımı bu panoda şu an olanın yerine geçer. **Kaydet**'e basana kadar hiçbir şey kaydedilmez ve mevcut düzeninizi önce **Panolarım**'a kaydederek saklayabilirsiniz. Ücretsiz planda **Yapay zeka ile tasarla** sizi planlara yönlendirir. Ayrıca Cora Mobile'da yapay zeka veri paylaşımının açık olmasını gerektirir. Ayrıntılar [Cora'ya sorun](/help/mobile-assistant) sayfasında.

## Uzaktan okunmak için tasarlama {#designing-for-distance}

İnsanlar bir duvar ekranını telefondan daha uzaktan ve genellikle hızlı bir bakışla okur.

- Önemli parametrelerinizi ikiye iki yapın. Alkalinite, sıcaklık ve pH yanına yürümeden okumak isteyeceğiniz şeylerdir.
- Kontrolleri kenarlara koyun. Priz kutucukları uzandığınız kutucuklardır ve kenarlarda onlara dokunmak daha kolaydır.
- Kutucukları konuya göre gruplayın. Dozajla ilgili her şeyi bir arada, akışla ilgili her şeyi bir arada tutun, çünkü bir duvarı alan alan tararsınız.
- Eser elementleri küçük tutun. Onlar ve yavaş değişen diğer sayılar başvuru içindir, bu yüzden bire bir bir değer kutucuğu yeterlidir.

## Düzenleri kaydetme ve yeniden kullanma {#saving-layouts}

Düzenleyicide yaptığınız hiçbir şey **Kaydet**'e basana kadar etkili olmaz. Kaydedilmemiş değişikliklerle çıkarsanız Cora önce **Değişiklikler atılsın mı?** diye sorar.

**Panolarım**, dönmek istediğiniz tasarımları tutar. Bu ekranda değil hesabınızda saklanırlar, bu yüzden hesabınızdaki her Cora Max, başka bir akvaryum ya da yedek bir ekran için onları yükleyebilir.

- **Bu tasarımı kaydet**, düzenleyicide olanı saklar. En fazla 30 tane tutabilirsiniz.
- **Yükle**, kayıtlı bir tasarımı düzenleyiciye koyar. Telefonunuzdan kaydedilen tasarımlar **Telefon** olarak işaretlenir.
- Yüklemeden önce Cora kaç kutucuğun aktarılacağını söyler. Aktarılamayan her şey, örneğin bu akvaryumun bildirmediği bir ölçüm ya da bu akvaryumda olmayan bir cihaz, nedeniyle birlikte **Geride kalanlar:** altında listelenir.

Örneğin her gün kullandığınız yoğun bir düzen ve akvaryumda çalışırken kullanacağınız büyük kutucuklu bir düzen tutabilirsiniz.

## Birden fazla akvaryum {#multiple-tanks}

Her akvaryumun kendi düzeni vardır. O akvaryuma geçin ve akvaryum menüsünden **Pano düzeni**'ni açın ya da **Ayarlar → [o akvaryum] → Pano düzeni** yolunu kullanın.
