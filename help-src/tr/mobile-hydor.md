---
title: Hydor Koralia Wi-Fi pompaları
description: Bir Hydor Koralia Wi-Fi dalga pompasını Cora'ya ekleyin, akışını ya da günlük zamanlamasını ayarlayın, besleme için duraklatın ve otomasyonlardan ve sesle kontrol edin.
section: Cora Mobile
reviewed: 2026-12-23
order: 21
group: Equipment
twin: max-device-control
---

Bir Hydor Koralia Wi-Fi dalga pompasını Cora'ya eklemek ve çalıştırmak için bu sayfayı kullanın: tüm gün için bir akış, bir günlük zamanlama ya da bir besleme duraklaması. **Cihazlar → Cihaz ekle → Hydor** ile başlayın.

## Nelere ihtiyacınız var {#what-you-need}

- Akvaryumda, pompayla aynı Wi-Fi ağında bir Cora Max. Telefonunuz pompayla asla doğrudan konuşmaz. Her komut o Cora Max'e gider, o da onu ev Wi-Fi'niz üzerinden pompaya gönderir. Cora Max yoksa **Hydor** satırında **Cora Max Gerektirir** yazar ve satır soluk kalır.
- Hydor uygulamasında ve Wi-Fi'nizde zaten kurulmuş pompa.
- Hydor hesabınızın e-postası ve şifresi ya da Hydor uygulamasındaki pompa adı veya MAC adresi.

## Cora pompayla nasıl konuşur {#how-cora-talks-to-the-pump}

Koralia Wi-Fi pompaları yalnızca komut alır. Ayarlarını ya da zamanlamalarını geri bildirmezler. Bu yüzden pompanın sayfası, pompanın ne yaptığını söylediğini değil, Cora'nın ona en son ne gönderdiğini gösterir. Sayfadaki **(i)** düğmesi aynı şeyi anlatır.

Cora'da ayarlanan bir zamanlama Hydor uygulamasında da görünmez. Hydor uygulamasında bir zamanlama kaydederseniz, pompadaki Cora zamanlamasının yerini alır ve Cora bu değişikliği göremez.

Komutları pompanın Wi-Fi'sindeki Cora Max gönderir. Ana cihazı Cora Max olmayan akvaryumda Hydor işini akvaryumdaki en düşük numaralı canlı Cora Max yapar, bu yüzden çalışmaya devam eder. Akvaryumdaki, o Wi-Fi'de olmayan ikinci bir Cora Max de pompayı kontrol edebilir: başka bir Cora Max'ten ya da uygulamadan gelen komutlar Cora Cloud üzerinden pompanın Wi-Fi'sindeki Cora Max'e gider. Ses ve otomasyonlar aynı yolu izler.

Kartların altında şu not yer alır: *Bu pompa yalnızca komut alır ve geri bildirim vermez. Bu yüzden burada ayarlanan bir zamanlamayı Hydor uygulaması göstermez.* **(i)** düğmesi, *Cora bu pompayla nasıl konuşur*, nedenini açıklar.

## Pompa ekleme {#adding-a-pump}

1. **Cihazlar → Cihaz ekle → Hydor** yoluna gidin. **Hydor pompası ekle** ekranı açılır.
2. Hydor uygulamasında kullandığınız e-posta ve şifreyle giriş yapın ve **Bağlan**'a dokunun. Cora Hydor şifrenizi pompalarınızı okumak için bir kez kullanır ve asla kaydetmez. Hydor hesabınızı başka bir yolla oluşturduysanız ve şifreniz yoksa, Hydor uygulamasında **Şifremi unuttum** ile bir şifre belirleyin ya da **Adresi elle girin**'e dokunun.
3. Cora Max, Wi-Fi ağında Hydor pompalarını arar. Bu birkaç saniye sürer. Cora Max'in şu anda göremediği bir pompa **Wi-Fi'de görülmedi** olarak işaretlenir. Yine de ekleyebilirsiniz, ama açık olduğunu ve aynı Wi-Fi'de olduğunu kontrol edin.
4. Pompanızda **Ekle**'ye dokunun. **Bu pompayı ekle** içinde bir **Ad** verin, **Akvaryum**'u seçin ve **Pompa ekle**'ye dokunun.

Hydor pompa adlarını kendi bulutunda tutar, bu yüzden burada verdiğiniz ad yalnızca Cora'da geçerlidir. Bir pompa aynı anda tek bir akvaryuma aittir.

Pompanız listede yoksa Hydor uygulamasını açın, menüsünde **Sync**'e dokunun, sonra **Tekrar deneyin**'e dokunun.

**Adresi elle girme.** Hydor uygulamasının gösterdiği pompa adını (*Aqamai_KPM_a6:e5:7c:37:40:4d* gibi görünür) ya da pompanın MAC adresini **Pompa adresi** içine yazın. Cora modeli bundan anlayamazsa **Model** altında **Hydor Koralia Wi-Fi S** ya da **M**'yi seçin, sonra **Ekle**'ye dokunun.

## Pompanın sayfası {#the-pumps-page}

Pompayı **Cihazlar** sekmesinden açın. En üstte **Çevrimiçi** mi **Çevrimdışı** mı olduğunu ve Cora'nın en son ne yaptığını görürsünüz, örneğin **Cora tarafından 08:53 saatinde ayarlandı**, **Kayıtlı programını çalıştırıyor** ya da **12:30 saatine kadar besleniyor**. Yeni bir pompada **Henüz Cora tarafından ayarlanmadı** yazar.

Sayfa Cora Mobile'daki her dalga pompası sayfası gibi düzenlenmiştir. Üstteki kartta güç anahtarı, *Dalga · %20-80* gibi geçerli ayar ve **Besleme** bulunur. Son komut pompaya ulaşmadıysa nedenini burada görürsünüz.

Altında **Manuel** ile **Zamanlama** arasında seçim yapın, her birinin kendi kartı vardır. Çalışan tarafta **çalışıyor** yazar. **Zamanlama**'yı seçmek pompanın kayıtlı zamanlamasını başlatır. **Manuel**'yı seçmek son tüm gün ayarına geri döner.

### Manuel {#same-all-day}

Bir modu tüm gün çalıştırmak için ona dokunun: **Dalga**, **Yumuşak**, **Sabit**, **Rastgele** ya da **Gece**. Sonra şunları ayarlayın:

- **Akış**, 0 ile %100 arasında.
- **Düşük akış**, bir **Dalga**, **Yumuşak** ya da **Rastgele** deseninin düştüğü alt akış.
- **Dalga periyodu**, 0,25 ile 2,5 saniye arasında, yalnızca **Dalga** için.

Bir kaydırıcı yeni değerini bıraktığınızda gönderir.

Cora, **Manuel** ayarını pompaya tek planlı bir program olarak kaydeder, pompayı kapattığınızda da aynısını yapar. Canlı bir komut tek başına yalnızca yaklaşık 10 ila 20 dakika geçerli kalır, sonra pompa kayıtlı programına döner; kalıcı olmasını kaydetmek sağlar. Kendi zamanlamanız Cora'da saklı kalır ve **Zamanlama** onu geri getirir.

Pompa, Hydor uygulamasında ayarladığınız ve Cora'nın okuyamadığı bir zamanlamayı çalıştırıyor olabilirse, pompayı ilk kapatışınızda ya da burada **Manuel** ayarladığınızda Cora sorar: *Hydor uygulamasındaki zamanlama değiştirilsin mi?* Değiştirmek için **Devam**'a, korumak için **İptal**'e dokunun. Ses ve otomasyonlar sormaz, komutu uygular.

### Besleme duraklaması {#feeding}

**Besleme** altında **5**, **10**, **15** ya da **30** dakikaya dokunun. Pompa duraklama boyunca durur ve sayfa geri sayar (*Besleme · 4:32 kaldı*). Erken bitirmek için **Beslemeyi bitir**'e dokunun. Bir Hydor pompası kendi başına bir durdurmayı yalnızca yaklaşık 10 ila 20 dakika tutar, bu yüzden Cora Max besleme sürdükçe komutu göndermeye devam eder ve pompa tüm duraklama boyunca durur. Duraklama bittiğinde Cora Max pompanın yaptığı şeyi geri koyar, bu yüzden sayfayı açık tutmanız gerekmez.

### Zamanlama {#schedule}

Zamanlama, her gün yinelenen planlar kümesidir. Her planın bir başlangıç ve bitiş saati, bir modu ve akışı vardır. Planlar tam saatte ya da buçukta başlar ve biter, bir günde en fazla 48 plan olur. Bir plan gece boyunca sürebilir.

Her değişiklik zamanlama düzenleyicisinden geçer. **Düzenle**, bir plana dokunmak ve **Zamanlamaya ekle** düzenleyiciyi o plan ya da yeni bir plan değiştirilmeye hazır halde açar. **Uygula**'ya dokunana kadar pompaya hiçbir şey gönderilmez; bu düğme tüm günü tek seferde gönderir (*Program kaydedildi ve çalışıyor.*). Pompa Hydor uygulamasında ayarladığınız bir zamanlamayı çalıştırıyor olabilirse Cora o anda sorar: *Hydor uygulamasındaki zamanlama değiştirilsin mi?* Düzenleyiciyi kaydetmeden kapatırsanız Cora önce sorar. Günün planı olmayan kısımları grafiğin altında gösterilir ve pompa o sırada boşta kalır. Var olan bir planla çakışan yeni bir plan, o yarım saatlerin yerini alır.

Zamanlamanın menüsünde şunlar var:

- **Zamanlamayı şuraya kopyala…**: akvaryumdaki diğer pompaları (Hydor, Jecod) işaretleyin ve **İncele**'ye dokunun. Her pompa kopyalanan günle kendi düzenleyicisinde açılır ve ayrı ayrı kaydedilir. [Ekipman zamanlamaları](/help/mobile-schedules#copying-a-program-between-pumps) sayfasına bakın.
- **Şuradan kopyala…**: akvaryumlarınızdan herhangi birindeki başka bir dalga pompasının zamanlamasını alın. Her plan en yakın Hydor modunu alır, saatler yarım saatlere kayar ve kopya, nelerin değiştiğini gösteren bir listeyle düzenleyicide açılır.
- **Zamanlamayı farklı kaydet…**: bu günü bir adla saklayın, en fazla 60 karakter.
- **Kayıtlı zamanlamalar…**: kayıtlı bir zamanlama seçin ve **Düzenleyiciye yükle**'ye dokunun. Kaydettiğinizde pompanın tüm gününün yerini alır. Kayıtlı zamanlamalar akvaryuma aittir, bu yüzden üzerindeki her Hydor pompası onları kullanabilir.
- **Bu zamanlamayı paylaş** ve **Bir zamanlama kodu yapıştır…**: yapıştırılan bir kod da düzenleyicide açılır ve **Uygula**'ya dokunana kadar hiçbir şey gönderilmez.

### Yeniden adlandırma ve kaldırma {#renaming-and-removing}

Sağ üstteki üç nokta menüsünde **Yeniden adlandır**, **Ayarlar** ve **Cihazı kaldır** var. Bir pompayı kaldırmak Cora'nın onu kontrol etmesini durdurur. Pompa o anda ne yapıyorsa onu yapmaya devam eder ve pompada hiçbir şey sıfırlanmaz.

## Panoda {#on-the-dashboard}

Bir Hydor kutucuğunu telefonunuzda ve Cora Max'te ekleyebilirsiniz. Telefonda pano düzenleyicisinde **Kutucuk ekle** düğmesine dokunun, **Dalga pompası**'nı (*Bu akvaryumdaki herhangi bir dalga pompası veya gyre*) seçin, sonra pompayı seçin. Cora Max'te pano düzenleyicisinde bir **Dalga pompası** kutucuğu ekleyip pompayı seçin. Kutucuk akışı ve pompanın ne çalıştırdığını gösterir ve ona dokunmak pompanın sayfasını açar. Ayrıntılar [Cora Max'ten ekipman kontrolü](/help/max-device-control#hydor) sayfasında.

## Otomasyonlar {#automations}

**Ayarlar → Otomasyonlar** içinde **Hydor dalga pompasını kontrol et** eylemini ekleyin. Hydor pompası olan akvaryumlarda görünür ve her tetikleyiciyle çalışır.

**Pompa**'yı, sonra **Eylem**'i seçin:

- **Mod ayarla**: **Mod**'u, sonra **Akış**'ı seçin, Dalga, Yumuşak ya da Rastgele için **Düşük akış**'ı da. Dalga ayrıca **Dalga periyodu**'na sahiptir.
- **Kapat**.
- **Kayıtlı programı çalıştır**.
- **Besleme duraklatmasını bitir**.
- **Besleme için duraklat**: 5, 10, 15 ya da 30 dakika.

Pompa listesinde her pompa Cora'da verdiğiniz adla görünür; adlandırmadıysanız modeli ve MAC adresinin son dört karakteriyle, örneğin *Hydor Koralia Wi-Fi M 404d*. MAC adresi pompa sayfasının üç nokta menüsündeki **Ayarlar** altında, **Bağlantı** bölümündedir. Otomasyon listesinde bir Hydor adımı sözcüklerle anlatılır, örneğin *Hydor pompasını kapat* ya da *Hydor pompasını 10 dk duraklat*. Kurallar hakkında daha fazlası [Otomasyonlar ve sahneler](/help/mobile-automation) sayfasında.

## Ses ve Cora Assistant {#voice}

Cora'dan bir mod ve akış ayarlamasını, pompayı kapatmasını, kayıtlı programını çalıştırmasını ya da bir besleme duraklaması başlatmasını veya bitirmesini isteyebilirsiniz, örneğin *"Hydor'u yüzde 70 dalga yap."* Cora neyi değiştireceğini söyler ve evetinizi bekler. Akvaryumda birden fazla Hydor pompası varsa hangisi olduğunu sorar. Pompa çalıştığını onaylayamadığı için Cora komutun gönderildiğini söyler. Ses ve otomasyonlar bir programı düzenleyemez. Ayrıntılar [Cora'ya sorun](/help/mobile-assistant) sayfasında. Cora ayrıca pompayı 1 ile 120 dakika kapatıp kendiliğinden geri açabilir.

## Evden uzakta neler çalışır {#away-from-home}

Sayfadaki her şey her yerden çalışır, çünkü her komut evdeki Cora Max üzerinden gider. O Cora Max'in açık, çevrimiçi ve pompayla aynı Wi-Fi'de olması gerekir. Cora Max'in 45 saniye içinde almadığı bir komut düşürülür. Hiçbir şey geç gönderilmez, bu yüzden tekrar deneyin.

## Uyarılar {#alerts}

Cora Max her pompayı varsayılan olarak 30 dakikada bir kontrol eder, tıpkı bir Jecod pompası gibi; bunu her pompa için **Bağlantı kontrolü** altında değiştirebilirsiniz (5 ya da 15 dakika, 30 dakika, 1, 3 ya da 6 saat veya Kapalı). Cora Max, sayfasını açtığınızda pompayı bir kez de kontrol eder; yenile düğmesi de pompayı hemen kontrol eder. Bir kontrolü kaçıran pompa bir sonraki aralığında yeniden kontrol edilir. Üç kontrol kaçırılınca (varsayılanda 90 dakika) sayfa pompayı **Çevrimdışı** gösterir ve *bildirim yapmıyor*, geri geldiğinde de *tekrar bildiriyor* bildirimi alırsınız. Hiç yanıt vermemiş bir pompa bunu tetiklemez. Ayrıntılar [Uyarılar ve eşikler](/help/mobile-alerts#stopped-reporting) sayfasında.

## Etkinlik günlüğünde {#activity}

Hydor komutları, telefonda ve Cora Max'te Etkinlik günlüğünde **Dalga pompası** satırları olarak görünür: örneğin *Kapatıldı*, *Yumuşak %35-45 olarak ayarlandı*, *Zamanlama çalıştırıldı*, *Zamanlama değiştirildi*, *Besleme için duraklatıldı (10 dk)*, *Besleme sonlandırıldı*. Her satır ayrıca neyin istediğini de gösterir.

## Sorun giderme {#troubleshooting}

- *Cora Max yanıt vermedi. Açık ve çevrimiçi olduğundan emin olun.* Akvaryumdaki Cora Max komutu almadı. Açık ve bağlı olduğunu kontrol edin.
- *Pompa yanıt vermedi. Wi-Fi'ye bağlı olduğundan emin olun.* Komut Cora Max'e ulaştı ama pompa yanıt vermedi. Pompanın güç aldığını ve Cora Max ile aynı Wi-Fi'de olduğunu kontrol edin.
- *Cora bunu pompaya gönderemedi.* Tekrar deneyin. Sürerse pompayı Hydor uygulamasında kontrol edin.
- *Hydor bu e-posta ve şifreyi kabul etmedi.* Hydor uygulamasındaki girişi kullanın ya da adresi elle girin.
- *Bu pompa zaten bir akvaryuma bağlı.* Önce onu diğer akvaryumdan kaldırın.
- Pompa Cora'nın gösterdiğini yapmıyor. Biri Hydor uygulamasında bir zamanlama kaydetmiş olabilir, bu da Cora'nınkinin yerini alır. Göndermek için Cora'da yeniden **Zamanlama**'yı ya da bir ayarı seçin.

Aynı pompanın duvar ekranındaki hâli [Cora Max'ten ekipman kontrolü](/help/max-device-control#hydor) sayfasında anlatılır.
