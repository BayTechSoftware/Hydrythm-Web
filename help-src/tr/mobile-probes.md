---
title: Parametre Eşlemesi ve problar
description: Her cihazın ölçümlerini tek listede görün, her ölçümün hangi parametre olarak göründüğünü ve hangi cihazın beslediğini seçin, prob kalibrasyonunu ve temizliğini kaydedin.
section: Cora Mobile
reviewed: 2026-12-22
order: 15
group: Equipment
---

Her ölçümün hangi parametre olarak görüneceğini ve iki cihaz aynı şeyi bildirdiğinde hangisine güveneceğini Cora'ya söylemek için **Parametre Eşlemesi**'ni kullanın. **Ayarlar**'a gidin, akvaryumu açın ve **Parametre Eşlemesi**'ne dokunun.

![Cora Mobile'da akvaryum ayarları, Parametre Eşlemesi ve Bağlı iş ortaklarıyla](img/mobile-tank-settings.webp "Ayarlar, sonra akvaryumunuz: Parametre Eşlemesi, Ölçümler ve uyarılar altındadır.")

**Akvaryumu düzenle** ile **Uyarı eşikleri** arasında yer alır. Panodaki akvaryum menüsünde bulunan **Akvaryumu düzenle** içinde bu seçenek yoktur. Ona Neptune Apex cihaz sayfalarından da ulaşabilirsiniz.

Ekran tek bir cihaz listesidir ve üstünde bir arama alanı (**Parametre ara**) vardır. Arama parametre adlarına, ölçüm adlarına, cihazlara ve markalara bakar. Aynı arama alanı her parametre seçicisinde bulunur.

## Tek bir cihaz listesi {#mapping}

![Cora Mobile'da Parametre Eşlemesi, bir cihaz açık](img/mobile-probe-mapping.webp "Tek bir cihaz listesi. Ölçümlerini ve her birinin ne olarak gösterildiğini görmek için bir cihazı açın.")

Cora'ya hangi probun akvaryumun hangi parametresi olduğunu söylemek için probun ölçümünü bu listede bulun ve **Gösterim** altındaki parametreyi değiştirmek için ona dokunun.

Arama alanının altında Cora ekranı tek satırda anlatır: her cihazın ölçümleri ve hangi akvaryum parametresi olarak gösterildikleri. Değiştirmek için bir ölçüme dokunun.

- **Her cihaz, ona verdiğiniz adla görünür.** Adı olmayan bir cihaz markasının altında görünür, aynı markadan adsız iki cihaz numaralanır ("AquaWiz 1", "AquaWiz 2"). Seri numaraları ve cihaz kimlikleri hiçbir zaman ad olarak kullanılmaz; cihazın kendi sayfasında **Ayrıntıları göster** düğmesinin arkasındadır. Bkz. [Bir cihazın sayfası](/help/mobile-devices#a-devices-page).
- **Her ölçüm, onu gerçekten bildiren cihazın altında listelenir.** Her satır cihazın ölçüm için kullandığı adı, son değerini ve **Gösterim**'i, yani beslediği akvaryum parametresini gösterir. Gizlediğiniz bir ölçümde **Gösterilmiyor** yazar.
- **Bir akvaryumun tek bir Neptune Apex'i vardır**, onu kaç Cora cihazı okursa okusun. Probları tek bir **Apex** bölümünün (ya da ona verdiğiniz adın) altında tek listedir. DŌS ya da Trident gibi bir Apex genişletme modülü kendi adıyla listelenir. Ölçümleri başka yere yönlendirilemez; birine dokunmak bunun yerine parametreyi yeniden adlandırmanızı sağlar.
- **Başka akvaryumlarla paylaşılan bir cihaz, bağlı olduğu her akvaryumun listesinde görünür.** Bölümünde *Şu akvaryumlarda da var:* ve diğer akvaryumların adları, ardından *Buradaki değişiklikler yalnızca bu akvaryuma uygulanır.* yazar.
- **İki ya da daha az ölçümü olan bir cihaz açık başlar**; daha uzun olan kapalı başlar ve ölçüm sayısını gösterir, ölçümlerinden biri başka bir cihazla aynı parametreyi paylaşıyorsa o hariç. Açmak ya da kapatmak için cihazın adına dokunun. Arama yaparken tüm eşleşmeler açıktır.

Cora standart ölçüm adlarını kendisi tanır, bu yüzden çoğu satır zaten doğru parametreyi gösterir. Yalnızca yerleştiremediği birkaçını düzeltin.

Bir değişiklik seçtiğiniz anda kaydedilir ve Kaydet düğmesi yoktur. Bir sonraki ölçümler geldiğinde çalışmaya başlar. Burada yaptığınız bir düzeltme geçmişi yeniden yazmaz: geçmiş ölçümler olduğu yerde kalır, yalnızca o andan sonra kaydedilenler değişir. Bu düzenden önce yaptığınız eşlemeler olduğu gibi korunur.

:::warning Cora gizlediğiniz bir ölçümü göremez
Cihaz çalıştığı halde bir parametrede hiç ölçüm görünmüyorsa ölçümünde **Gösterilmiyor** yazıp yazmadığına bakın.
:::

:::note Sızıntı sensörü burada yeniden atanamaz
Bir sızıntı sensörünün alarmı kendi adına bağlıdır, bu yüzden satırında *Sızıntı alarmı bu ada bağlı olduğundan burada değiştirilemez.* yazar. Her zamanki gibi çalışır.
:::

:::note Güncelleme bekleyen cihazlar
Yazılım güncellemesi bekleyen bir cihazda *Buradaki değişiklikler bu cihazın yazılım güncellemesinden sonra geçerli olur.* yazar. Seçiminiz kaydedilir ve güncelleme kurulunca uygulanır.
:::


## Bir ölçümün neyi göstereceğini seçme {#shows-as}

Bir ölçümün neyi göstereceğini değiştirmek için:

1. **Ayarlar**'a gidin, **Akvaryumlar** altında akvaryumunuza dokunun, sonra **Parametre Eşlemesi**'ne dokunun.
2. Bir cihazın adına dokunarak açın. Bir ölçümü daha hızlı bulmak için adının bir kısmını **Parametre ara** alanına yazın.
3. Ölçüme dokunun. **Bu ölçümü şu olarak göster** açılır.
4. Göstermesini istediğiniz parametreye dokunun. Seçiminiz hemen kaydedilir ve sayfa kapanır.
5. Listede ölçümün **Gösterim** etiketine bakın. Artık seçtiğiniz parametrenin adını söyler.

![Bu ölçümü şu olarak göster, parametreleriniz ve her birinin ölçümlerini nereden aldığıyla](img/mobile-probes-shows-as.webp "Her parametre ölçümlerinin nereden geldiğini söyler: bir cihaz, şu anda hiçbiri ya da ICP sonuçlarınız.")

**Bu ölçümü şu olarak göster**'i açmak için bir ölçüme dokunun. En üstte ölçümün kendisi vardır: cihaz, ölçümün adı ve değeri. Altında:

- **Parametreleriniz** bu akvaryumun her parametresini listeler. Her seçenek ölçümlerinin nereden geldiğini söyler, böylece benzer iki ad arasında tahmin yürütmeniz gerekmez:
  - *Kaynak:* ve onu besleyen cihazın adı, ya da bu ölçüm zaten o parametre olarak gösteriliyorsa *Ayrıca kaynak:* ve başka bir cihazın adı.
  - Cihazı susmuş bir parametre için, geçen süreyle birlikte *Şu anda hiçbir cihaz beslemiyor. Son değer …*
  - Yalnızca kendi sonuçlarınız olan bir parametre için, son değerle birlikte *Kendi test sonuçlarınızdan* ya da *ICP sonuçlarından*.

  Bir parametrenin yanındaki kalem (**Yeniden adlandır**) ona kendi adınızı verir. Panonuzda, uyarılarda ve Reef Buddy'de görünen budur. Sıfırlamak için adı boş bırakın.
- **Daha fazla parametre** kapalıdır. Bu akvaryumda henüz olmayan standart parametreleri içerir.
- **Yeni parametre…** diğer parametrelerinizden ayrı, kendi başına bir parametre oluşturur. Aşağıya bakın.
- **Bu ölçümü gösterme** (*Cora bunu yok sayar*) ölçümün herhangi bir parametre olarak kaydedilmesini engeller. Gizlenen bir ölçüm hiçbir panoda görünmez ve uyarı tetiklemez.

Sayfa *Seçtiğiniz anda kaydedilir. Geçmiş ölçümler olduğu yerde kalır.* ile biter.

![Bu ölçümü şu olarak göster sayfasının sonu: Daha fazla parametre, Yeni parametre ve Bu ölçümü gösterme](img/mobile-probes-shows-as-end.webp "Daha fazla parametre, Yeni parametre… ve Bu ölçümü gösterme için sona kaydırın.")

### Yeni parametre {#new-parameter}

Bir ölçüm aynı adlı bir başkasıyla karışmasın istiyorsanız **Yeni parametre…** seçeneğini kullanın, örneğin sump'taki ikinci bir pH probu. Cora **Yeni parametre**'yi açar ve o cihazdan gelen ölçümün kendi parametresi olarak gösterileceğini, biriminin cihazdan geleceğini açıklar.

1. **Bu ölçümü şu olarak göster** sayfasında sona kaydırın ve **Yeni parametre…** seçeneğine dokunun.
2. Bir **Ad** yazın. İstediğiniz bir ad, örneğin *pH sump* veya *pH 2*, en fazla 32 karakter.
3. **Oluştur**'a dokunun. Ad boş olduğu sürece **Oluştur** gri kalır. **İptal** pencereyi kapatır ve hiçbir şeyi değiştirmez.

![Yeni parametre penceresi](img/mobile-probes-new-parameter.webp "Yeni parametre: Ölçüm kendi parametresini alır, birimi cihazdan gelir.")

Ölçüm artık yeni parametreyi besler. Ad, yazdığınız yazımı korur. Zaten sahip olduğunuz bir parametrenin adını yazarsanız ölçüm ona katılır ve adı değişmez. Başka bir parametreden uyarı aralığı kopyalanmaz.

Yeni parametre, panoya bir widget eklediğinizde hemen görünür, bu yüzden beklemeden seçebilirsiniz.

## Testler ve laboratuvar sonuçları {#tests-and-lab-results}

Kendi test kiti sonuçlarınız ve ICP sonuçlarınız en altta, **Testler ve laboratuvar sonuçları** içinde listelenir. Tek bir ICP raporu bile onlarca eleman içerdiğinden bölüm kapalı başlar. Açmak için dokunun. Sonuçlar **ICP sonuçları** ve **Test sonuçlarınız** altında gruplanır.

Her sonuç, bir cihazın ölçümüyle aynı şekilde bir parametreye eşlenir. **Bu ölçümü şu olarak göster**'i açmak ve hangi parametre olarak görüneceğini seçmek için birine dokunun, örneğin bir test kitinin pH'ını bir probun pH'ından ayrı tutmak için. Cora bunu bölümde söyler: yeni sonuçlar seçiminize göre görünür, eskiler olduğu yerde kalır. Bir test ya da ICP sonucu asla atılmaz, bu yüzden onlar için **Bu ölçümü gösterme** sunulmaz.

Yukarıdaki hiçbir ölçümün beslemediği ve test olmayan parametreler **Diğer parametreler** altında listelenir. Yeniden adlandırmak için birine dokunun.

## Bir parametre için birden fazla prob {#multiple-probes}

İki ölçüm aynı parametre olarak gösteriliyorsa, ister aynı cihazdaki iki probdan ister iki farklı cihazdan gelsin, listenin en üstünde bir afiş görünür. Örneğin *pH, 2 cihazdan ölçüm alıyor* (ya da *2 probdan*) der ve ardından Cora'nın ne yaptığını söyler: *En yenisi gösteriliyor.* ya da seçtiğiniz cihaz için *kullanılıyor*. Sayfayı açmak için ona ya da **Birini seçin**'e dokunun.

- **En yeni ölçüm** (*En son bildiren cihaz*) Cora'nın en son bildiren cihazı kullanmasını sağlar. Diğerleri geçmişte kalır.
- Yalnızca onu izlemek için bir cihaz ya da prob seçin. Her biri değerini ve kaç dakika önce bildirdiğini gösterir. Seçiminiz o parametre için akvaryumun her yerinde geçerlidir: kutucuğu, grafiği ve uyarıları, yalnızca tek bir widget değil.
- **Birini ayrı göster** (*Örneğin sump'taki ikinci bir prob*) **Hangisi ayrı gösterilsin?** diye sorar, sonra seçtiğiniz için **Bu ölçümü şu olarak göster**'i açar.

Seçtiğiniz bir cihaz bildirmeyi bırakırsa afiş *… tarihinden beri veri göndermiyor* der, saati gösterir ve **En yenisini kullan**'ı önerir. Böylece ölü bir prob bir ölçümü takılı bırakamaz.

Kaynakları [parametre görünümünde](/help/mobile-metric-detail) karşılaştırabilirsiniz.

İki kaynak aynı parametreyi bildirdiğinde en yeni ölçüm kazanır. Ekrandaki bir değerin yerini, hangi cihazdan gelirse gelsin, yalnızca daha geç bir ölçüm zamanı olan bir ölçüm alır. Daha eski bir ölçüm ya da eski bir ölçümü yeniden gönderen bir cihaz geçmişe gider ve güncel değerin üzerine yazmaz. Bir cihaz seçtiyseniz Cora onun yerine o cihazı izler.

Akvaryum profilinde de bir **Parametre Kaynakları** bölümü vardır (yeni bir akvaryum oluştururken gizlidir). Aynı şeyi daha kısa bir biçimde ayarlar. Her cihazı ve her ölçümü tek yerde görmek istediğinizde Parametre Eşlemesi'ni kullanın.

## Prob bakımını kaydetme {#recording-probe-care}

Problar zamanla kayar. Bir probu kalibre ettiğinizde, temizlediğinizde ya da değiştirdiğinizde Cora'ya söyleyin, böylece ölçümdeki sıçramayı akvaryumda gerçek bir değişiklik sanmaz.

1. Panoda parametrenin widget'ına dokunun, örneğin pH, sıcaklık, tuzluluk ya da ORP.
2. Üst çubuktaki **Prob bakımını kaydet**'e (sensör simgesi) dokunun.
3. Ne yaptığınızı seçin: **Kalibre Edildi**, **Temizlendi**, **Değiştirildi**, **Yeniden Konumlandırıldı** ya da **Referansla Karşılaştırıldı**. Bir **Referans ölçüm** ve not ekleyebilirsiniz.
4. **Prob bakımını kaydet**'e dokunun.

Parametre görünümü bundan sonra o probun ne zaman kalibre edildiğini gösterir. Prob bakımı tekrarlanan bir [bakım görevi](/help/mobile-maintenance) olarak da iyi işler.

:::note Kalibrasyon tarihleri uyuşmazlıkları açıklar
Bir prob ile bir test kiti farklı sonuç verdiğinde probu en son ne zaman kalibre ettiğinize bakın. Yanıt genellikle budur.
:::
