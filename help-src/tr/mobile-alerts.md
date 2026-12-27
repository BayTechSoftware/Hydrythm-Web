---
title: Uyarılar ve eşikler
description: Her ölçüm için sağlıklı aralığı ayarlayın, bir uyarının sizi ne sıklıkla bilgilendirebileceğini seçin ve bir cihazın neden "bildirim yapmıyor" olduğunu öğrenin.
section: Cora Mobile
reviewed: 2026-12-22
order: 24
group: Alerts and automation
twin: max-alerts
---

Bir ölçüm onun için belirlediğiniz aralığın dışına çıktığında bir uyarı alırsınız. Bu sayfa bu aralıkları ayarlamayı, bir uyarı tetiklendiğinde ne olduğunu ve Cora'nın bir cihazın bildirmeyi bıraktığını söylemeden önce ne kadar beklediğini anlatır.

**Uyarı eşikleri** sayfasını açmak için panoda **Bu akvaryum için daha fazlası → Kayıtlar** altında **Uyarı eşikleri**'ne dokunun. Uyarı aralıkları Ayarlar → akvaryumunuz → **Uyarı eşikleri** yolunda da var.

![Cora Mobile'da Uyarı eşikleri sayfasının Etkin sekmesi](img/mobile-alerts.webp "Etkin uyarılar, her biri önem düzeyi, onu neyin tetiklediği ve ne zaman tetiklendiğiyle, ayrıca Kuralı görüntüle ve Bu uyarıyı açıkla.")

## Uyarı eşikleri sayfası {#alert-center}

İki sekmesi vardır. **Etkin**, şu anda açık olan uyarıları bir sayı rozetiyle listeler. **Kurallar**, onları oluşturan kuralları tutar.

Her etkin uyarı parametreyi ve akvaryumu, onu tetikleyen ölçümü, kısa bir açıklamayı, bir önem düzeyi çipini, tetiklenen kuralın türünü (**Eşik** ya da **Değişim Hızı**) ve ne zaman tetiklendiğini gösterir. İki düğmesi vardır:

- **Kuralı görüntüle**, aralığı ayarlayabilmeniz için arkasındaki kuralı açar. Bir DŌS ya da ReefDose kafasının azalması ya da kaçırılan bir doz gibi bir dozaj pompası uyarısında bu düğme bunun yerine **Dozaj pompasını aç**'tır. O dozaj pompasının uyarılarıyla birlikte sayfasını açar.
- **Bu uyarıyı açıkla**, uyarı hakkında gönderilmeye hazır bir soruyla Cora Assistant'ı açar. Kontrol edin, isterseniz değiştirin, sonra gönderin.

## Kurallar sekmesi {#rules}

![Kurallar sekmesi](img/mobile-alert-rules.webp "Parametreye göre gruplanmış kurallar, her biri kendi anahtarıyla.")

Kurallar parametreye göre gruplanır. Her kuralın satırında kendi anahtarı vardır, böylece birini açmadan kapatabilirsiniz. Bir satır, uyarısı açıkken **Şu anda tetikleniyor**'u ya da en son ne zaman tetiklendiğini (veya **Hiç tetiklenmedi**) de gösterir.

Bir dozaj kafasının kuralları kafanın adıyla ve neyi izlediğiyle adlandırılır, örneğin *İyot · kalan gün* ya da *İyot · kalan*. Kaçırılan bir doz *İyot · kaçırılan dozaj* olarak görünür. Her DŌS'un ve her ReefDose'un burada kendine ait tek bir satırı vardır ve kafa uyarıları tek tek listelenmez. O dozaj pompasının sayfasını açmak için satıra dokunun. [Dozaj pompası uyarıları](/help/mobile-device-control#doser-alerts) bölümüne bakın.

En altta:

- **Önerilen kuralları ekle**, Cora'nın önerdiği kurallardan eksik olanları ekler. Zaten kuralı olan bir parametreyi atlar. Hiç kuralı olmayan bir akvaryumda bu düğmede **Varsayılan Kuralları Ekle** yazar.
- **Özel Kural Ekle**, kendi kuralınızı kurar. Parametreyi ve **Kural türü**'nü, **Eşik** ya da **Değişim Hızı**, seçin. Sağ alttaki **Kural Ekle** düğmesi de aynı şeyi yapar.

### Bir kuralı düzenleme {#editing-a-rule}

Açmak için bir kuralın satırına dokunun. Şunları bulursunuz:

- Aralığın kendisi olan **Uyarı minimumu** ve **Uyarı maksimumu**. Üst ya da alt sınır için birini boş bırakın.
- Cora'nın önerdiği aralığı geri getiren **Önerilen**.
- **Gösterge min** ve **Gösterge maks** ile **Gösterge Aralığı (Cora ekranı)**. Bunlar yalnızca Cora Max'teki göstergenin ölçeğini ayarlar. Asla uyarı oluşturmaz.
- [Aşağıda](#cooldowns) açıklanan **Uyarılar arası bekleme süresi**.
- **Etkin** ve bir silme düğmesi.

Reaktifi biten bir Trident gibi bir cihaz arızası kuralının aralığı yoktur. Yalnızca bekleme süresini seçersiniz.

## Aralık ayarlama {#setting-a-range}

Cora'nın değerlendirebildiği parametrelerin bir hedef aralığı vardır. Varsayılanlar akvaryumu kurduğunuzda akvaryum türünüzden ve yaşından gelir ve mantıklı bir başlangıçtır. Bir parametrenin kullanılabilir bir aralığı yoksa Cora onu değerlendirmez ve widget'ı nötr gri kalır.

Bir aralığı değiştirmenin en hızlı yolu panoda parametrenin widget'ına uzun basmaktır. Bu, eşiklerini açar. Normal bir dokunuş ise parametre görünümünü açar.

![Cora Mobile'da pH için Eşiği Düzenle sayfası](img/mobile-threshold-sheet.webp "Uyarı minimumu ve maksimumu, Cora Max için gösterge aralığı ve uyarılar arası bekleme süresi.")

Parametrenin henüz kuralı yoksa alanlar Cora'nın varsayılanıyla başlar ve altındaki bir not bunu söyler. Kendi değerinizi ayarlamak için herhangi bir değeri değiştirin.

Şunları ayarlayabilirsiniz:

- alkalinite ya da sıcaklık gibi şeyler için alt ve üst değeri olan bir aralık
- nitrat ya da fosfat gibi düşük olmasının sorun olmadığı şeyler için yalnızca üst değeri olan bir üst sınır
- yalnızca alt değeri olan bir alt sınır

:::tip Akvaryumunuzun gerçekte çalıştığı aralığı ayarlayın
Varsayılanlar yalnızca bir başlangıç noktasıdır. 6 dKH'de çalışan düşük besinli bir akvaryum, bir tablo 8–9 diyor diye "yanlış" değildir. Çalıştığınız aralığı ayarlayın, Cora da *siz* kaydığınızda size söylesin.
:::

## Bir uyarıyı ne tetikler {#what-triggers-an-alert}

Bir uyarı, bir ölçüm bir eşiği geçtiğinde tetiklenir. Cora her ölçümü geldikçe kontrol eder. Sürekli ölçüm gönderen bir cihazda, örneğin bir kontrolcü ya da prob, yeni bir uyarı için aralığınızın aynı tarafında art arda iki ölçüm gerekir, bu yüzden tek bir sapan ölçüm uyarı oluşturmaz. Kendi girdiğiniz bir test, bir ICP sonucu ya da bir AquaWiz ölçümü hemen sayılır, çünkü her biri ayrı bir testtir.

Değişim hızı kuralı bir parametrenin nerede durduğu yerine ne kadar hızlı hareket ettiğini izler. Bir değişimin hızı sayıdan daha önemli olduğunda kullanın.

Bir uyarı açıldığında aynı şey hakkında sizi bilgilendirmeye devam etmez. Sizi ne zaman yeniden bilgilendirebileceğine kuralın [bekleme süresi](#cooldowns) karar verir.

## Uyarılar nerede görünür

- Ana sekmelerin sağ üstündeki zil geçmişinizi tutar. Sayı kaç tanesini okumadığınızı gösterir. Ayrıntılar [Bildirimler](/help/mobile-notifications) sayfasında.
- O kategori açıksa telefonunuza bir anlık bildirim ulaşır.
- Panodaki widget turuncuya ya da kırmızıya döner.
- Cora Max aynı uyarıları ekranında gösterir.

## Ekipman ilgi gerektirdiğinde {#equipment-faults}

Bazı uyarılar bir ölçümle değil ekipmanla ilgilidir. Bir Trident ya da Jecod pompası gibi bir cihaz arıza bildirdiğinde Cora akvaryumu ve cihazı adlandıran bir bildirim gönderir, örneğin *"Salon: Ana pompa dikkat gerektiriyor"*. Ayrıca sıkışmış bir rotor gibi neyin yanlış olduğunu da söyler. Arıza giderildiğinde ikinci bir bildirim alırsınız: *"Salon: Ana pompa tekrar normal"*. İkisi de **Ayarlar → Bildirimler** içinde **Ekipman Arızaları** altına girer.

Bir AquaWiz KH Controller, her AquaWiz için ve Cora Max olmadan da, şu durumlarda aynı türde uyarı verir:

- dozaj pompası arıza bildirdiğinde;
- pH probu bozulduğunda ya da ömrünün sonuna yaklaştığında.

Alkalinite takviyesi azaldığında uyarı, kontrolörde belirlediğiniz uyarı seviyesini kullanır. Bunu yine **Uyarı eşikleri** sayfasından değiştirebilirsiniz. Su kutusu seviyesi bir saatten uzun süre düşük ya da yüksek kalırsa da uyarı gelir, ancak bunun için Cora Max'in saatlik okuması gerekir (bkz. [Cora Max'ten ekipman kontrolü](/help/max-device-control#aquawiz-hourly)): AquaWiz'in 12 saatlik bulut okuması bunu taşımaz.

Cora Max, manuel dozlamadan sonra bir DŌS kafasının durduğunu doğrulayamazsa bir kez kritik bildirim alırsınız, *"[Kafa]: hâlâ dozluyor olabilir"*. O kafanın sayfasındaki kırmızı bir şerit, telefonda ve Cora Max'te, Apex Fusion'ı açıp kafayı yeniden Auto konumuna almanızı söyler ve Cora onu durdurmayı denemeye devam eder. Kafayı Apex Fusion'da kontrol ettikten sonra şeritteki **Kafayı Fusion'da kontrol ettim** düğmesine dokunup onaylayın. Telefonda istek akvaryumun Cora Max'i üzerinden gider ve telefon *"Cora Max'ten uyarıyı temizlemesi istendi. Cora Max bunu yapınca burada kaybolur."* der.


Bir EcoTech Radion ışığı aynı türde bir uyarı verebilir: bir arıza (ısı, fan ya da LED), 5 dakikadan fazla sapan bir saat veya sıcak bir LED. Hangilerini istediğinizi **Radion ayarları** içindeki **Uyarılar** altından seçin ([EcoTech](/help/mobile-ecotech#radion) sayfasına bakın). Bir Versa dozlayıcının dolum uyarıları [Sarf malzemeleri](/help/mobile-consumables) sayfasındadır.


## Yanıtlayan cihazınız dinlemeyi bırakırsa {#not-listening}

Evinizdeki bir Cora Max, **Yanıtlayan cihaz**, "Hey Cora" için dinler. Çevrimiçi olduğu hâlde 15 dakikadan uzun süredir dinlemiyorsa *"[Ad]: "Hey Cora" dinlenmiyor"* bildirimini alırsınız. O Cora Max'i yeniden başlatın ya da **Ayarlar → Cora Assistant** içinden başka birini seçin. Yeniden dinlemeye başladığında *"[Ad]: yeniden dinliyor"* gelir. **Uyandırma sözcüğü** anahtarı kapalıysa bu uyarıyı almazsınız. **Ayarlar → Bildirimler** içinde **Ekipman Arızaları** altındadır. Çevrimdışı bir Cora Max'in kendi uyarısı vardır.

## Bir cihaz bildirmeyi bıraktı {#stopped-reporting}

Bağlı bir cihaz sessizleştiğinde Cora *"[Cihaz]: bildirim yapmıyor"* gönderir. Bu cihazın bozuk olduğu anlamına gelmez, yalnızca Cora'nın bir süredir ondan haber almadığı anlamına gelir. Geri geldiğinde ikinci bir bildirim alırsınız: *"[Cihaz]: tekrar bildiriyor"*.

Cora'nın ne kadar beklediği cihaza bağlıdır:

| Cihaz | Cora'nın beklediği süre |
|---|---|
| Neptune Apex | Güncelleme olmadan yaklaşık 30 dakika |
| Red Sea ReefBeat | Yaklaşık 30 dakika |
| AquaWiz | Yaklaşık 25 saat, çünkü AquaWiz Cora'nın bulutunu yalnızca 12 saatte bir okumasına izin verir |
| Jecod pompaları | Pompanın okuma aralığına göre üst üste üç kaçırılan ölçüm (varsayılan 30 dakikalık aralıkta 90 dakika) |
| Hydor | Pompanın kontrol aralığına göre üst üste üç kaçırılan kontrol (varsayılan 30 dakikalık aralıkta 90 dakika) |
| GNC | Işığın okuma aralığına göre üst üste üç kaçırılan ölçüm ve hiçbir zaman bir saatten az değil (varsayılan 30 dakikalık aralıkta 90 dakika). Cora Max'in ya da bağlı GNC hesabınızın ışıktan haber alması yeterlidir |
| ATI Straton X | **Işık yanıt vermiyor**: ışığın okuma aralığında art arda üç kaçırılan okuma, hiçbir zaman bir saatten az değil. Işığın ayarlarında ayrıca **Aşırı sıcaklık uyarısı** (LED 1, LED 2 veya denetleyici 60 °C'de; hepsi 57 °C'nin altına inince kapanır) ve saat uyarısı (**Saat 5 dk'dan fazla sapmış**; dakikayı siz ayarlarsınız) vardır. Üçü de varsayılan olarak açıktır |
| Kamera | Cora Max ağınızdaki her kamerayı 5 dakikada bir kontrol eder. 15 dakika yanıt gelmezse uyarı kameranın adıyla birlikte gelir ve kamera yeniden yanıt verince kendiliğinden kapanır. Bir kamera, Cora Max ona en az bir kez ulaştıktan sonra izlenir |
| EcoTech Radion ve Versa | Ağın okuma aralığına göre üst üste üç kaçırılan ölçüm (varsayılan 30 dakikalık aralıkta 90 dakika). **Işık yanıt vermeyi durdurursa** altında daha uzun bir süre ayarladıysanız Cora o kadar bekler |
| Inkbird oda havası monitörü | Monitörün kendi aralığına göre üst üste üç kaçırılan ölçüm (varsayılan 5 ile 15 dakika) |

Neyi kontrol edeceğiniz Cora'nın cihazı nasıl okuduğuna bağlıdır.

- Apex, ReefBeat, Hydor ve Jecod'u bir Cora Max Wi-Fi üzerinden okur. Cihazın gücünü ve Wi-Fi'sini, ayrıca onu okuyan Cora Max'in açık ve çevrimiçi olduğunu kontrol edin.

- EcoTech, GNC, ATI ve Inkbird'ü bir Cora Max Bluetooth üzerinden okur. Gücü, cihazın Cora Max'in Bluetooth menzili içinde olduğunu ve Cora Max'in açık olduğunu kontrol edin.

- AquaWiz, üreticideki hesabınız üzerinden okunur. Cora Mobile'da cihazın sayfasındaki hesap bağlantısını kontrol edin.


Bu bildirimler **Ayarlar → Bildirimler** içinde **Ekipman Arızaları** altına girer.


Bir Red Sea akvaryumu, hiçbir telefon ya da Cora Max ReefBeat ekipmanını okumadığında *"Red Sea değerleri güncellenmiyor"* şeridini de gösterebilir. Bir **Birincil Cora Max** seçmek için ona dokunun. Tam çözüm [Sorun giderme](/help/troubleshooting#red-sea-readings-have-stopped-updating) sayfasında.

## Size nelerin ulaşacağını seçme {#choosing-what-reaches-you}

**Ayarlar → Bildirimler** içinde hangi kategorilerin size anlık bildirim gönderebileceğini seçersiniz. [Geceleri sessiz tutmayı](/help/mobile-notifications#quiet-at-night) da anlatan [Bildirimler](/help/mobile-notifications) sayfasına bakın.

Reef Buddy'nin kendine ait bir anahtarı yoktur. Zamanlaması, Ayarlar'da Bildirimler'in hemen altındaki **Özet saati** satırıdır. Ücretsiz planda özet bildirimi yoktur.

:::note Bir şey değişmedikçe Cora sessiz kalır
Günlük özet, akvaryum başına günde bir bildirimdir. Size ihtiyaç olmayan bir günde genellikle her şeyin yolunda olduğunu söylemek yerine sessiz kalır. Cora bildirim gönderiyorsa bir şey değişmiştir.
:::

## Bekleme süreleri: aynı uyarının sizi ne sıklıkla bilgilendirebileceği {#cooldowns}

Her kuralın kendi **Uyarılar arası bekleme süresi** vardır. Onu kuralı eklerken ya da düzenlerken ayarlarsınız. Hiç ayarlanmamış bir kural 1 sa kullanır.

Bekleme süresi uyarıyı gizlemez. Yalnızca Cora'nın onun hakkında ne sıklıkla bildirim göndereceğini sınırlar. Ölçüm yine değerlendirilir ve uyarı bütün süre boyunca widget'ta ve zilin altında kalır.

15 dk, 30 dk, 1 sa, 2 sa, 4 sa, 8 sa, 1 gün, 3 gün ya da 1 hafta seçebilirsiniz.

Kısa bir bekleme süresi sıcaklık gibi hızlı değişen bir ölçüme uyar. Bir haftaya kadar uzun bir süre ise bir parça beklerken günlerce yanlış kalan bir şeye uyar, örneğin reaktifi biten bir Trident ya da boş bir dozaj kabı.

:::note Ertele Cora Max'tedir
Cora Mobile'da etkin bir uyarıda Ertele düğmesi yoktur. Ertele akvaryumdaki Cora Max ekranındadır ve uyarıyı burada seçtiğiniz bekleme süresi boyunca susturur. Telefonunuzda bir şey hakkında ne sıklıkla haber alacağınızı kural başına bekleme süresiyle değiştirirsiniz.
:::

## Bir uyarının temizlenmesi {#clearing-an-alert}

Bir uyarı, ölçüm aralığa küçük bir pay ile geri döndüğünde kendiliğinden temizlenir, örneğin pH için 0,05 ya da sıcaklık için 0,2 °C (0,36 °F). Böylece sınırın tam üstünde duran bir ölçüm uyarıyı tekrar tekrar açıp kapatmaz. Sizin kapatmanız gereken bir şey yoktur. Temizlendiğinde tek bir bildirim alırsınız, örneğin *"Salon: Alkalinite normale döndü"*. Sorun daha sonra geri gelirse yeni bir uyarı alırsınız.

:::note Tek bir sıçrama sessiz kalır
Sürekli ölçüm gönderen bir cihazda yeni bir uyarı için art arda iki aralık dışı ölçüm gerekir, bu yüzden tek bir sıçrama yok sayılır. Sıçramaya devam eden bir prob yine de bir uyarı tetikler. Bir kaynak güvenilmezse onu yeniden kalibre edin ya da widget'ı farklı bir kaynağa yönlendirin. Eşiği genişletmeyin.
:::

Bazen ölçüm yanlıştır ve akvaryum iyidir, örneğin bir probun kalibrasyona ihtiyacı olduğunda. Bu durumda kaynağı düzeltin. Kötü bir probu susturmak için bir eşiği genişletirseniz bir sonraki gerçek sorunu da kaçırırsınız.

## Bir uyarıyı kapatma {#turning-an-alert-off}

**Kurallar** sekmesinde kuralın satırındaki anahtarı kapatın. Cora kuralı ve aralığını saklar, böylece onu yeniden kurmadan tekrar açabilirsiniz.

Bir kural kapalıyken Cora o ölçümü değerlendirmez. Widget'ı nötr gri kalır ve asla uyarı vermez.

:::warning Bir parametreyi aralığını silmeden kapatın
Bir kuralı silmek Cora'nın o ölçümü değerlendirmesini her zaman durdurmaz. Varsayılan referans bantları değeri yine renklendirir ve özeti yine besleyebilir. Kuralın anahtarını kullanın.
:::
