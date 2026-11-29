---
title: Etkinlik ve zaman çizelgesi
description: Ekipmanınıza gönderilen her değişikliği, onu kimin ya da neyin istediğini ve çalışıp çalışmadığını görün, bir tarihin çevresinde akvaryumun zaman çizelgesini okuyun.
section: Cora Mobile
reviewed: 2026-11-29
order: 31
group: Records
twin: max-activity
---

Etkinlik, ekipmanınızda bir şeyi değiştirmeye yönelik her denemeyi listeler: priz açıp kapatma, besleme döngüleri, dozajlar ve bir sahnenin ya da otomasyonun yaptığı her şey. Her satır, isteği neyin verdiğini ve ardından ne olduğunu gösterir. Çalışmayan istekler de buna dahildir.


**Ayarlar → Etkinlik** yoluna gidin. Birden fazla akvaryumunuz varsa üstteki akvaryum çipleriyle seçin.

Bir ReefATO+'ın süreli dolumu **Süreli dolum** olarak görünür. Cora Max, manuel dozlamadan sonra bir DŌS kafasının durduğunu doğrulayamadıysa satırın ayrıntısı bunu söyler ve Apex Fusion'ı açıp kafayı yeniden Auto konumuna almanızı ister.

![Cora Mobile'da etkinlik](img/mobile-activity.webp "Üstte sonuç açıklaması, altında her işlem sonucu, nedeni ve yoluyla.")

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
| **Otomasyon kuralı** | Bir [otomasyon ya da sahne](/help/mobile-automation) yaptı |
| **Cora Cloud'dan gönderildi** | Hesabınızdan Cora Cloud üzerinden geldi |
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

Etkinlik ekipmanla ilgilidir. Ekranda adı **Akvaryum Hikayesi** olan akvaryum zaman çizelgesi ise akvaryumla ilgilidir. Günlük kayıtlarını, bakımı, canlılardaki değişiklikleri, su testlerini ve uyarıları tarih sırasıyla, aradaki kilometre taşlarıyla birlikte dizer.

Açmak için [günlüğe](/help/mobile-journal) gidin ve üstteki **Akvaryum zaman çizelgesi** simgesine dokunun. Üstteki çiplerle yalnızca **Günlük**, **Bakım**, **Canlılar**, **Su testleri** ya da **Uyarılar**'ı ya da **Tümü**'nü gösterin. **Eski hikayeyi yükle** daha geriye gider. Buradan **Yeni Kayıt** da ekleyebilir ya da sesle kayıt yazdırabilirsiniz.

*"Bir şey ne yaptı?"* sorusunun yanıtı için Etkinlik'e, *"Bu tarihin çevresinde neler oluyordu?"* sorusunun yanıtı için zaman çizelgesine bakın.

:::note Zaman çizelgesini günlükle birlikte kullanın
Zaman çizelgesi Cora'nın kaydettiklerini toplar. Günlük ise sizin ne yaptığınızı ve nedenini tutar. Bir tarihin çevresindeki neden ve sonucu görmek için ikisini yan yana okuyun.
:::
