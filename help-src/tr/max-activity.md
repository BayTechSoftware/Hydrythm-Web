---
title: Cora Max'te etkinlik günlüğü
description: Bir komutun ekipmanınıza gerçekten ulaşıp ulaşmadığını, onu kimin ya da neyin istediğini ve neden reddedildiğini Cora Max'te kontrol edin.
section: Cora Max
reviewed: 2026-12-22
order: 14
group: Records
twin: mobile-activity
---

Etkinlik günlüğü, ekipmanınızda bir şeyi değiştirme denemelerinin ve her birinin sonucunun kaydıdır: priz açıp kapatma, dozajlar, pompa ve ışık ayarları, zamanlamalar gibi. Telefonunuzun gösterdiği kayıtla aynıdır. İstediğiniz bir şey olmamış gibi görünüyorsa ilk buraya bakın.

**Akvaryum menüsünden** (üst çubukta akvaryum adına dokunun) ya da **Ayarlar → [akvaryumunuz] → Etkinlik günlüğü** yolundan açın.

![Cora Max'te etkinlik günlüğü](img/max-activity.webp "Üstteki açıklama her sonucun anlamını anlatır.")

## Her kayıt size ne söyler {#what-each-entry-tells-you}

Her satırda ekipman ve istenen şey (örneğin *Ana pompa: Kapatıldı*) ile saat yazar. Bir değer, kafa ya da port varsa satır onu da gösterir. Ayrıca iki bilgi daha verir.

Hydor komutları, telefonda ve Cora Max'te Etkinlik günlüğünde **Dalga pompası** satırları olarak görünür: örneğin *Kapatıldı*, *Yumuşak %35-45 olarak ayarlandı*, *Zamanlama çalıştırıldı*, *Zamanlama değiştirildi*, *Besleme için duraklatıldı (10 dk)*, *Besleme sonlandırıldı*. Her satır ayrıca neyin istediğini de gösterir.

GNC ışığı eylemleri de telefonda ve Cora Max'te Etkinlik günlüğünde görünür: bir fırtınayı (süresiyle) başlatma ya da durdurma ve manuel renkleri başlatma ya da bitirme. Her satır ayrıca neyin istediğini de gösterir, örneğin siz, bir otomasyon ya da sesle Cora.
ATI Straton X ışığının eylemleri de Etkinlik günlüğü içinde, **ATI** altında, telefonunuzda ve Cora Max'te görünür. Her satır ayrıca eylemi neyin istediğini de söyler.


Bir sahnenin ya da otomasyonun ne yaptığını görmek için **Ev**'e (ya da **Tümü**'ne) dokunun.

**Akvaryum, Ev veya Tümü.** Üstte üç çip durur: akvaryumunuzun adı, **Ev** ve **Tümü**. **Ev**, hiçbir akvaryuma ait olmayan işlemleri listeler. Hiçbir akvaryuma ya da birden fazlasına dokunan bir sahne veya otomasyon **Sahne** satırını (*Sahne çalıştırıldı*) buraya yazar. **Tümü**, akvaryumu ve Ev'i birlikte, en yeni önce gösterir.

**İsteği ne verdi.** Örneğin **Bu Cora'da dokunuldu**, **Bu Cora'da sesle**, **Cora uygulaması**, **Cora uygulamasında sesle**, **Otomasyon kuralı**, **Cora Cloud'dan gönderildi** ya da **Cihazda değiştirildi**.


**Komut hangi yoldan gitti.** **LAN**, komutun kendi ağınız üzerinden gittiği anlamına gelir. **BULUT ÜZERİNDEN**, Cora Cloud üzerinden gittiği anlamına gelir. Birden fazla Cora Max'iniz varsa kayıt, komutu hangisinin uyguladığını da söyler.

## Cora dışında yapılan değişiklikler {#outside-changes}

Cihazın üzerinde ya da üreticinin uygulamasında açılıp kapatılan bir Neptune Apex prizi veya Red Sea ReefRun pompası **Cihazda değiştirildi** olarak görünür. Bir Apex prizi elle Açık ya da Kapalı yapıldığında sayılır. Apex programının Otomatik modda yaptıkları günlüğe yazılmaz.
Aynısı Meross prizleri için de geçerlidir.

Yalnızca açma ve kapama kaydedilir, hızlar ve modlar kaydedilmez. Cora değişikliği bir sonraki okumasında fark eder, bu yüzden satırdaki saat birkaç dakika geç olabilir. Jecod pompaları da kaydedilir. Daha seyrek okunurlar, siz değiştirmedikçe 30 dakikada bir, bu yüzden satırları o kadar geç gelebilir. Cora cihazı okumazken yapılan bir açma kapama kaydedilmez, örneğin bu Cora Max kapalıyken. Cora kimin açıp kapattığını bilemediğinde satırı yazmaz.

## Dört sonuç

Ekranın üstündeki açıklama bunları tekrarlar.

| Sonuç | Anlamı |
|---|---|
| **Onaylandı** | Ekipman işi yaptığını bildirdi |
| **Onaylanmadı** | Komut gönderildi ama yanıt gelmedi. Çalışıp çalışmadığını bilmiyoruz |
| **Reddedildi** | Çalışmadı. Bir güvenlik kuralı, bir kilit ya da ekipmanın kendisi reddetti |
| **Değişiklik yok** | Ekipman zaten istediğiniz durumdaydı |

**Reddedildi** ya da **Onaylanmadı** kaydının altındaki satır nedenini ve tekrar denemeden önce neyi kontrol etmeniz gerektiğini söyler. Örneğin: *Hiçbir cihaz zamanında yanıt vermedi, yani komut yine de çalışmış OLABİLİR. Tekrarlamadan önce ekipmanı kontrol edin.*

Bir ReefATO+'ın süreli dolumu **Süreli dolum** olarak görünür. Cora Max, manuel dozlamadan sonra bir DŌS kafasının durduğunu doğrulayamadıysa kayıt bunu söyler ve Apex Fusion'ı açıp kafayı yeniden Auto konumuna almanızı ister.

## Bir şey olmadığında

Dokunmatik ekranda, gönderilmiş ama hiç onaylanmamış bir komut ile çalışmış bir komut aynı görünür. Farkı bu ekranda görürsünüz.

1. İstediğiniz şeyin kaydını bulun.
2. **Reddedildi** ise altındaki nedeni okuyun. Hiçbir şey çalışmadı.
3. **Onaylanmadı** ise aynı şeyi iki kez yapmamak için tekrar denemeden önce ekipmanın kendisini kontrol edin.

Hâlâ anlam veremiyorsanız [Bir şeyin neden değiştiğini bulma](/help/troubleshooting#establishing-why-something-changed) bölümüne bakın.

## Günlükle birlikte okuyun

Etkinlik günlüğü, sistemin yaptıklarını gösterir. [Günlük](/help/max-records#journal) ise sizin elle yaptıklarınızı. İkisi birlikte çoğu sürprizi açıklar.
