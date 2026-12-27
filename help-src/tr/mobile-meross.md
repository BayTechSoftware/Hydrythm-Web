---
title: Meross uzatma prizleri
description: Bir Meross uzatma prizi ekleyin, her prize ad verin, Cora'dan açıp kapatın, otomasyonlarla zamanlama kurun ve Meross prizinin neleri sunmadığını görün.
section: Cora Mobile
reviewed: 2026-12-22
order: 22
group: Equipment
twin: max-meross
---

Meross uzatma prizi, ev ağınızda Cora Max'inizle çalışan Wi-Fi'li bir uzatma prizidir. Her priz Cora'da kendi başına bir priz olur. USB portları tek priz sayılır, çünkü uzatma prizi onları birlikte açıp kapatır. **Hepsini kapat** ve **Hepsini aç** prizleri tek tek sırayla değiştirir ve önce sorar, böylece tek bir dokunuş yanlışlıkla her şeyi kapatamaz. Telefonunuz uzatma prizle hiç doğrudan konuşmaz: telefonunuzdan gelen her komut Cora Cloud üzerinden onu tutan Cora Max'e gider, o da ağınızda açıp kapatır. Cora, Meross ile bağlantılı değildir.

## Nelere ihtiyacınız var {#what-you-need}

- Akvaryumda, açık ve çevrimiçi bir Cora Max.
- Önce Meross uygulamasında kurulmuş bir uzatma prizi, 2.4 GHz Wi-Fi üzerinde, Cora Max'inizin kullandığı aynı ağ. Apple Home ile de çalışan bir model Apple Home'da da olabilir. Bu sorun değildir.
- Meross hesabınızın e-postası ve şifresi.

## Uzatma prizi ekleme {#adding}

1. **Cihazlar → Cihaz ekle → Diğer markalar → Meross** yolunu izleyin.
2. Meross hesabınızla giriş yapın. Cora buna bir kez ihtiyaç duyar: Cora Max'inizin uzatma prizi ile konuşmasını sağlayan anahtarı almak için. Şifreniz saklanmaz. Meross bir kod isterse girin.
3. Cora'nın bulduğu uzatma prizini seçin. Cora Max'iniz onu ağınızda kendisi arar, yazacak bir adres yoktur. Listede yoksa **Tekrar ara**'ya dokunun.
4. Her prize neyin takılı olduğunu söyleyin (**Dönüş pompası**, **Isıtıcı**, **Işık**, **Skimmer** veya **Diğer**) ve ona bir ad verin. Prizler **Switch 1** ile **Switch 6** arasıdır, ayrıca **USB** vardır. Akvaryumu tüm uzatma prizi için bir kez seçin.
5. Uzatma prizinin hazır olduğu yazınca her priz akvaryumun priz listesinde yer alır.

## Açıp kapatma ve okuma {#switching}

Uzatma prizinin sayfası **Durum** bilgisini gösterir: **Çevrimiçi**, **Model**, **Yazılım** ve **IP adresi**, ayrıca her biri için açma kapama anahtarı olan priz listesi. Bir prize dokunup sayfasını açın: **Aç** veya **Kapat**, **Besleme için duraklat** (yalnızca dönüş pompası veya skimmer, priz 10 dakika kapanır ve Cora onu tekrar açar) ve **Neye takılı?**. Üç nokta menüsünde **Yeniden adlandır**, **Ayarlar** (prizi başka bir akvaryuma buradan taşırsınız) ve **Cihazı kaldır** (uzatma prizinin tamamı) bulunur. Panoda her prizin watt değil **Açık** veya **Kapalı** gösteren kendi **Priz** kutucuğu vardır. **Cihazlar** içinde bir uzatma prizi, **Güç ve prizler** altında tek satırdır. Her prizin altında bir sonraki zamanlaması görünür, örneğin *10:00 açılacak*.

## Zamanlamalar {#schedules}

Bir prizin sayfasında **Zamanlamalar** kartı vardır. Oradaki bir zamanlama, seçtiğiniz saatte ve günlerde o prizi **açan** veya **kapatan**, zaman tetikleyicili bir Cora otomasyonudur. **Otomasyonlar** içinde de görünür ve iki yerde de düzenleyebilirsiniz. Cora Cloud üzerinden çalışır, bu yüzden planlanan saatte internet olmalıdır. Uzatma prizinin Cora'nın kullandığı kendi zamanlaması yoktur.

## Bu uzatma prizinde olmayanlar {#not-available}

- Güç okuması yok: watt, voltaj, akım veya enerji yok.
- Ne uzatma prizinden ne de Cora'dan aşırı akım koruması yok. Bir prize ısıtıcı takılıysa ona kendi termostatını verin.
- **Elektrik kesintisinden sonra** ayarı yok. Elektrik gelince bir prizin ne yapacağını uzatma prizi belirler.
- Uzatma prizinin düğmesi veya ışığı için ayar yok ve uzatma prizinde saklanan zamanlama yok.

## Uzatma prizi çevrimdışı olunca {#offline}

Cora Max'iniz uzatma prizinden durumunu düzenli olarak ister. Priz 15 dakika boyunca veri göndermezse Cora onu çevrimdışı gösterir ve *veri göndermeyi durdurdu* uyarısını verir. Çevrimdışıyken kontrolleri soluk görünür ve bir komut hiçbir şey gönderilmeden reddedilir. Yönlendiriciniz uzatma prizine yeni bir adres verirse Cora Max onu kendisi yeniden bulur ve yeni adresi saklar. Yapmanız gereken bir şey yoktur.

## Otomasyonlar ve sahneler {#automations}

Her priz bir prizdir, bu yüzden onu kurallarda, sahnelerde ve Cora Assistant'ta **Açık** veya **Kapalı** olarak kullanabilirsiniz. Otomatik mod yoktur. [Bir prizin açılmasını veya kapanmasını](/help/mobile-automation#triggers) tetikleyici olarak kullanabilirsiniz ve veri göndermeyi bırakan bir uzatma prizi uyarı verir. Bkz. [Otomasyonlar ve sahneler](/help/mobile-automation). Her komut Etkinlik günlüğü içinde görünür.

## Sorun giderme {#troubleshooting}

- *Uzatma prizi bulunamıyor.* Prizin açık olduğunu, önce Meross uygulamasında kurulduğunu ve Cora Max'inizle aynı 2.4 GHz ağda olduğunu kontrol edin. Sonra **Tekrar ara**'ya dokunun.
- *Giriş başarısız oluyor.* Meross uygulamasında giriş yaparak e-postayı ve şifreyi kontrol edin. Meross bir kod isterse girin. Cora şifrenizi saklamaz, bu yüzden istediğiniz zaman yeniden giriş yapabilirsiniz.
- *Uzatma prizi çevrimdışıyken bir komut reddediliyor.* Hiçbir şey gönderilmedi. Uzatma prizinde elektrik ve Wi-Fi olduğunu, Cora Max'inizin açık ve çevrimiçi olduğunu kontrol edin. Priz yeniden veri göndermeye başlayınca kendiliğinden geri gelir.
- *Uzatma prizi adresini değiştirdi.* Yapmanız gereken bir şey yok. Cora Max onu yeniden bulur.
