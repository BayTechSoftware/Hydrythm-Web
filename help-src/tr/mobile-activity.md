---
title: Etkinlik günlüğü ve zaman çizelgesi
description: Ekipmanınıza gönderilen her değişikliği, onu kimin ya da neyin istediğini ve çalışıp çalışmadığını görün, bir tarihin çevresinde akvaryumun zaman çizelgesini okuyun.
section: Cora Mobile
reviewed: 2026-12-22
order: 32
group: Records
twin: max-activity
---

Etkinlik günlüğü, ekipmanınızda bir şeyi değiştirme denemelerini listeler: priz açıp kapatma, besleme döngüleri, dozajlar, pompa ve ışık ayarları, zamanlamalar ve bir sahnenin ya da otomasyonun yaptığı her şey. Her satır, isteği neyin verdiğini ve ardından ne olduğunu gösterir. Çalışmayan istekler de buna dahildir. Bir değer, kafa ya da port varsa satır onu da gösterir.

Hydor komutları, telefonda ve Cora Max'te Etkinlik günlüğünde **Dalga pompası** satırları olarak görünür: örneğin *Kapatıldı*, *Yumuşak 35-45% olarak ayarlandı*, *Zamanlama çalıştırıldı*, *Zamanlama değiştirildi*, *Besleme için duraklatıldı (10 dk)*, *Besleme sonlandırıldı*. Her satır ayrıca neyin istediğini de gösterir.

GNC ışığı eylemleri de telefonda ve Cora Max'te Etkinlik günlüğünde görünür: bir fırtınayı (süresiyle) başlatma ya da durdurma ve manuel renkleri başlatma ya da bitirme. Her satır ayrıca neyin istediğini de gösterir, örneğin siz, bir otomasyon ya da sesle Cora.
ATI Straton X ışığının eylemleri de Etkinlik günlüğü içinde, **ATI** altında, telefonunuzda ve Cora Max'te görünür. Her satır ayrıca eylemi neyin istediğini de söyler.


**Ayarlar**'a gidip **Etkinlik günlüğü** kutucuğuna dokunun ya da panoyu açıp **Bu akvaryum için daha fazlası → Kontrol** altında **Etkinlik günlüğü**'ne dokunun. Panodan açınca o akvaryumla açılır. Neyin gösterileceğini üstteki çiplerle seçin: **Tümü**, **Ev** veya akvaryumlarınızdan biri ([Tümü, Ev ve akvaryumlar](#scopes) bölümüne bakın).

Bir ReefATO+'ın süreli dolumu **Süreli dolum** olarak görünür. Cora Max, manuel dozlamadan sonra bir DŌS kafasının durduğunu doğrulayamadıysa satırın ayrıntısı bunu söyler ve Apex Fusion'ı açıp kafayı yeniden Auto konumuna almanızı ister.

![Cora Mobile'da etkinlik](img/mobile-activity.webp "Üstte sonuç açıklaması, altında her işlem sonucu, nedeni ve yoluyla.")

## Tümü, Ev ve akvaryumlar {#scopes}

Bir sahnenin ya da otomasyonun ne yaptığını görmek için **Etkinlik günlüğü**'nü açın ve **Ev**'e (ya da **Tümü**'ne) dokunun.

- **Bir akvaryum çipi**, o akvaryumda olanları listeler.
- **Ev**, hiçbir akvaryuma ait olmayan işlemleri listeler. Hiçbir akvaryuma ya da birden fazlasına dokunan bir sahne veya otomasyon **Sahne** satırını buraya yazar.
- **Tümü**, her akvaryumu ve Ev'i birlikte, en yeni önce gösterir. Her satırın başlığı akvaryumun adıyla ya da **Ev** ile başlar.

Hiç akvaryumunuz yoksa tek liste Ev'dir ve çipler gösterilmez.


## Cora dışında yapılan değişiklikler {#outside-changes}

Bazı ekipmanlar cihazın üzerinden ya da üreticinin uygulamasından da açılıp kapatılabilir. Cora, Neptune Apex prizleri ve Red Sea ReefRun pompaları için bunu da **Cihazda değiştirildi** olarak kaydeder. Bir Apex prizi elle Açık ya da Kapalı yapıldığında sayılır. Apex programının Otomatik modda yaptıkları günlüğe yazılmaz.
Aynısı Meross prizleri için de geçerlidir.

Yalnızca açma ve kapama kaydedilir, hızlar ve modlar kaydedilmez. Cora değişikliği bir sonraki okumasında fark eder, bu yüzden satırdaki saat birkaç dakika geç olabilir. Jecod pompaları da kaydedilir. Daha seyrek okunurlar, siz değiştirmedikçe 30 dakikada bir, bu yüzden satırları o kadar geç gelebilir. Cora cihazı okumazken yapılan bir açma kapama kaydedilmez, örneğin Cora Max kapalıyken. Cora kimin açıp kapattığını bilemediğinde satırı yazmaz.

## Sonuçların anlamı {#outcomes}

Her satırın bir sonucu vardır. Aynı açıklama ekranın üstünde **SONUÇLARIN ANLAMI** altında da yer alır.

| Sonuç | Anlamı |
|---|---|
| **Onaylandı** | Cihaz işi yaptığını bildirdi |
| **Onaylanmadı** | Gönderildi ama yanıt gelmedi. Cihaza ulaşmış da olabilir, ulaşmamış da |
| **Reddedildi** | Geri çevrildi ve çalışmadı. Nedenini görmek için satırı okuyun |
| **Değişiklik yok** | Ekipman zaten o durumdaydı, bu yüzden hiçbir şey gönderilmedi |

Bir ret farklıdır. *Zamanında yanıt veren cihaz olmadı*, isteğin yine de çalışmış olabileceği anlamına gelir. Tekrar denemeden önce ekipmanı kontrol edin.

Burada bulmak istediğiniz şey tam da sessizce hiçbir şey yapmamış bir komuttur. Bu yüzden başarısız ve değişiklik yapmayan istekler de çalışanlarla birlikte saklanır.

## Nedeni ne {#causes}

Her satır nedenini söyler:

| Neden | Anlamı |
|---|---|
| **Bu uygulama** | Cora Mobile'da dokundunuz |
| **Bu uygulamada ses** | Bu telefonda sesle istediniz |
| **Bir Cora'ya dokunuldu** | Biri bir Cora Max ekranını kullandı. Satırda hangisi olduğu yazar |
| **Bir Cora Max'te ses** | Biri bir Cora Max'e sesle komut verdi |
| **Cora Assistant** | Bir sohbette Cora Assistant'tan bunu yapmasını istediniz |
| **Otomasyon kuralı** | Bir [otomasyon ya da sahne](/help/mobile-automation) yaptı. Bir sahne veya otomasyon çalışması, adıyla tek bir **Sahne** satırı olarak görünür, *Sahne çalıştırıldı* |
| **Cora Cloud'dan gönderildi** | Hesabınızdan Cora Cloud üzerinden geldi |
| **Cihazda değiştirildi** | Cora dışında açılıp kapatıldı. [Cora dışında yapılan değişiklikler](#outside-changes) bölümüne bakın |
| **Bilinmeyen kaynak** | Cora nereden geldiğini ayırt edebilmeden önce kaydedildi |

## Nasıl ulaştı {#route}

Her satırda bir yol çipi de vardır. Bir şey ters gittiğinde, isteğin ekipmanınıza nasıl ulaştığı çoğu zaman nedenini açıklar.

| Çip | Anlamı |
|---|---|
| **LAN** | Kendi ağınız üzerinden doğrudan ekipmana gönderildi |
| **BULUT ÜZERİNDEN** | Cora'nın doğrudan erişemediği ekipman için hesabınız üzerinden gönderildi |
| **ROTA ?** | Yollar izlenmeye başlamadan önce kaydedildi, bu yüzden yol bilinmiyor |

Birden fazla Cora Max'iniz varsa satır, isteği hangisinin yerine getirdiğini de söyler.

## Akvaryum zaman çizelgesi {#tank-timeline}

Etkinlik günlüğü ekipmanla ilgilidir. Ekranda adı **Akvaryum Hikayesi** olan akvaryum zaman çizelgesi ise akvaryumla ilgilidir. Günlük kayıtlarını, bakımı, canlılardaki değişiklikleri, su testlerini ve uyarıları tarih sırasıyla, aradaki kilometre taşlarıyla birlikte dizer.

Açmak için [günlüğe](/help/mobile-journal) gidin ve üstteki **Akvaryum zaman çizelgesi** simgesine dokunun. Üstteki çiplerle yalnızca **Günlük**, **Bakım**, **Canlılar**, **Su testleri** ya da **Uyarılar**'ı ya da **Tümü**'nü gösterin. **Eski hikayeyi yükle** daha geriye gider. Buradan **Yeni Kayıt** da ekleyebilir ya da sesle kayıt yazdırabilirsiniz.

*"Bir şey ne yaptı?"* sorusunun yanıtı için Etkinlik günlüğüne, *"Bu tarihin çevresinde neler oluyordu?"* sorusunun yanıtı için zaman çizelgesine bakın.

:::note Zaman çizelgesini günlükle birlikte kullanın
Zaman çizelgesi Cora'nın kaydettiklerini toplar. Günlük ise sizin ne yaptığınızı ve nedenini tutar. Bir tarihin çevresindeki neden ve sonucu görmek için ikisini yan yana okuyun.
:::

### [akvaryumunuz] akvaryumunda neler oldu {#tank-story}

Bu kart zaman çizelgesinin en üstündedir. Son 32 günü gösterir: alkalinite ya da kalsiyum gibi bir su değerinin eğrisi ve bu günlerde kaydedilenler, örneğin günlük kayıtları, cihaz komutları, canlılar, dozaj ve bakım. Zaman yakınlığı nedeni kanıtlamaz.

Cora Max'te **Günlük**'ü açın ve üstteki **[akvaryumunuz] akvaryumunda neler oldu** düğmesine dokunun.

