---
title: Cora Max'te Meross uzatma prizleri
description: Cora Max'ten bir Meross uzatma prizi ekleyin, her prizi pano kutucuğundan açıp kapatın, otomasyonlarla zamanlama kurun ve çevrimdışı kalan prizi düzeltin.
section: Cora Max
reviewed: 2026-12-22
order: 8
group: Equipment
twin: mobile-meross
---

Meross uzatma prizi ile konuşan tek cihaz Cora Max'inizdir. Prizin bağlantısını tutar, onu ev ağınızda bulur ve her prizi açıp kapatır. Uzatma prizinin her prizi Cora'da kendi başına bir prizdir, USB portları tek prizdir. **Hepsini kapat** ve **Hepsini aç** prizleri tek tek sırayla değiştirir ve önce sorar. [Meross uzatma prizleri](/help/mobile-meross) sayfasındaki her şey Cora Max'te de geçerlidir. Cora, Meross ile bağlantılı değildir.

## Uzatma prizi ekleme {#adding}

1. **Cihazlar → Cihaz ekle → Diğer markalar → Meross** yolunu izleyin.
2. Meross hesabınızla giriş yapın. Cora buna bir kez ihtiyaç duyar: Cora Max'in uzatma prizi ile konuşmasını sağlayan anahtarı almak için. Şifreniz saklanmaz. Meross bir kod isterse girin.
3. Cora Max'in ağınızda bulduğu uzatma prizini seçin. Yazacak bir adres yoktur. Listede yoksa **Tekrar ara**'ya dokunun.
4. Her prize neyin takılı olduğunu söyleyin (**Dönüş pompası**, **Isıtıcı**, **Işık**, **Skimmer** veya **Diğer**) ve ona bir ad verin. Prizler **Switch 1** ile **Switch 6** arasıdır, ayrıca **USB** vardır. Akvaryumu tüm uzatma prizi için bir kez seçin.
5. Uzatma prizinin hazır olduğu yazınca her priz akvaryumun priz listesinde yer alır.

Uzatma prizi bulunamazsa önce Meross uygulamasında kurun ve Cora Max ile aynı 2.4 GHz ağda olduğunu kontrol edin.

## Açıp kapatma ve okuma {#switching}

Her priz bir prizdir. Pano kutucuğu watt değil **Açık** veya **Kapalı** gösterir, altında da bir sonraki zamanlaması (yoksa uzatma prizinin adı) yazar. Güç düğmesi prizi açıp kapatır, kutucuğa dokunmak prizin sayfasını, zamanlama düğmesi de zamanlamalarını açar. Küçük bir kutucukta bunun yerine **Açık** ya da **Kapalı** yazısının altındaki satıra dokunun. Kutucuk eklemek için [Cora Max panosunu düzenleme](/help/max-dashboard-editing#meross-tile) sayfasına bakın.

Uzatma prizini çalıştıran Cora Max'te açma kapama doğrudan ev ağınız üzerinden gider, bu yüzden internetiniz kesikken de çalışabilir. Telefonunuz, diğer Cora Max ekranları, zamanlamalar, sahneler ve otomasyonlar internet gerektirir. **Besleme için duraklat** (yalnızca dönüş pompası veya skimmer) prizi 10 dakika kapatır ve Cora onu tekrar açar. Uzatma prizinin sayfası **Çevrimiçi**, **Model**, **Ürün yazılımı** ve **IP adresi** ile prizlerinin listesini gösterir. **Cihazlar** içinde bir uzatma prizi, **Güç ve prizler** altında tek satırdır. Her prizin altında bir sonraki zamanlaması görünür, örneğin *10:00 açılacak*.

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

Her priz bir prizdir, bu yüzden onu kurallarda, sahnelerde ve Cora Assistant'ta **Açık** veya **Kapalı** olarak kullanabilirsiniz. Otomatik mod yoktur. [Bir prizin açılmasını veya kapanmasını](/help/mobile-automation#triggers) tetikleyici olarak kullanabilirsiniz ve veri göndermeyi bırakan bir uzatma prizi uyarı verir. [Otomasyonlar ve sahneler](/help/mobile-automation) sayfasına bakın. Her komut Etkinlik günlüğü içinde görünür.

## Sorun giderme {#troubleshooting}

- *Uzatma prizi bulunamıyor.* Prizin açık olduğunu, önce Meross uygulamasında kurulduğunu ve Cora Max'inizle aynı 2.4 GHz ağda olduğunu kontrol edin. Sonra **Tekrar ara**'ya dokunun.
- *Giriş başarısız oluyor.* Meross uygulamasında giriş yaparak e-postayı ve şifreyi kontrol edin. Meross bir kod isterse girin. Cora şifrenizi saklamaz, bu yüzden istediğiniz zaman yeniden giriş yapabilirsiniz.
- *Uzatma prizi çevrimdışıyken bir komut reddediliyor.* Hiçbir şey gönderilmedi. Uzatma prizinde elektrik ve Wi-Fi olduğunu, Cora Max'inizin açık ve çevrimiçi olduğunu kontrol edin. Priz yeniden veri göndermeye başlayınca kendiliğinden geri gelir.
- *Uzatma prizi adresini değiştirdi.* Yapmanız gereken bir şey yok. Cora Max onu yeniden bulur.
