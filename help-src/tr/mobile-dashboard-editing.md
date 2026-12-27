---
title: Panonuzu düzenleme
description: Widget ekleyin, taşıyın, boyutlandırın, kutucuk stili ve hazır düzen seçin, bölümleri sıralayın ve Cora Max panosunu telefonunuzdan düzenleyin.
section: Cora Mobile
reviewed: 2026-12-22
order: 8
group: Your dashboard
twin: max-dashboard-editing
---

Pano düzenleyici, bir akvaryumun panosunda hangi widget'ların görüneceğini ve nasıl yerleşeceğini belirler. Her akvaryumun kendi düzeni vardır ve bu düzen, giriş yaptığınız her telefona hesabınızla birlikte gelir.

## Düzenleyiciyi açma {#opening-the-editor}

**Parametreler** başlığının yanındaki **Panoyu düzenle**'ye dokunun. **Parametreler**'i gizlediyseniz düğme panonun en altındadır. Düzenleyici **Panoyu Düzenle** başlığıyla ve **Taşımak için bir kutucuğa uzun basın. Yapılandırmak için dokunun.** ipucuyla açılır.

![Cora Mobile'da Panoyu Düzenle ekranı](img/mobile-edit.webp "Üstte sütunlar, sonra bölümler, ardından adı ve türüyle her kutucuk. Kaldırmak için kırmızı çarpıya dokunun.")

## Sütun sayısını ayarlama {#setting-the-column-count}

Düzenleyicinin üstünde **SÜTUNLAR**'ın yanından **2**, **3** ya da **4**'ü seçin. Widget ekledikçe ızgara aşağı doğru uzar ve pano kaydırılır.

| Sütun | Ne zaman kullanılır |
|---|---|
| 2 | Az sayıda parametre izliyorsanız ve büyük kutucuklar istiyorsanız |
| 3 | Varsayılan. Çoğu akvaryum için uygun |
| 4 | Sık bir görünüm istiyorsanız ya da telefonunuz büyükse |

## Widget ekleme {#adding-a-widget}

1. Izgaranın altındaki **Kutucuk ekle**'ye ya da boş bir hücreye dokunun.
2. **Bir kutucuk ekle** içinde türünü seçin. Aşağıdaki tablo hepsini listeler.
3. Parametreyi, prizi ya da cihazı seçin.
4. Bir metrik için görünümü seçin: **Temel**, **Aralık**, **Eğilim**, **Değişim**, **Ayrıntılı**, **Gösterge**, **Grafik** ya da **Durum**. [Widget rehberi](/help/mobile-widgets) her birini anlatır.

| **Bir kutucuk ekle** içinde | Ne alırsınız |
|---|---|
| **Metrik** | Tek bir parametre |
| **Birleşik** | Tek kutucukta birkaç ölçüm |
| **Dozaj** | Akvaryumda dozaj kafası varsa, hepsi tek kutucukta |
| **Priz** | Bir priz, örneğin bir Apex prizi |
| **ReefBeat**, **Trident**, **DŌS**, **Jecod** | O ekipman için bir kutucuk |
| **Işık**, **Dalga pompası**, **Pompa**, **Skimmer**, **Dozaj pompası** | Markası ne olursa olsun akvaryumdaki o türden tüm cihazlar. ReefDose ya da Jecod dozaj pompası **Dozaj pompası** altındadır |

Ekipman satırlarının çoğu yalnızca akvaryumda o ekipman varsa görünür.

Yalnızca akvaryumda bulunan parametreleri görürsünüz. Kaynağı olmayan bir parametre, onu bildiren ekipmanı bağladığınızda ya da elle bir ölçüm girdiğinizde görünür.

Izgara en fazla 20 satır alır. Dolduğunda Cora **Pano dolu: önce bir kutucuk kaldırın.** der. Bir grafik yan yana iki boş hücre ister.

Bir Meross prizi **Priz** ile eklenir. Prizin adını, **Açık** ya da **Kapalı** durumunu, bir sonraki zamanlamasını ve bir güç düğmesini gösteren kendi kutucuğunu alır. Prizin sayfasını açmak için kutucuğa dokunun. Güç düğmesi prizi gerçekten açıp kapatır, bu yüzden önce hangisi olduğunu kontrol edin.

Akvaryumda aynı markadan iki ya da daha fazla ışık varsa **Kutucuk ekle** ayrıca grup kutucukları sunar: **Tüm ATI ışıkları**, **Tüm GNC ışıkları**. Bir grup kutucuğu, o grubun sayfasını açar.

Bir cihazı akvaryumdan çıkardığınızda kutucukları panodan kendiliğinden kalkar, telefonunuzda ve o akvaryumdaki her Cora Max'te. Cihazı gitmiş bir kutucuk **Bu cihaz artık bu akvaryumda değil** yazar ve hiçbir şey açmaz.

## Widget'ları yerleştirme {#arranging-widgets}

- Bir widget'ı taşımak için basılı tutun ve sürükleyin. Diğerleri onun çevresinde yer değiştirir.
- Bir widget'ı kaldırmak için köşesindeki kırmızı çarpıya ya da widget'a, ardından **Kaldır**'a dokunun. Geri getirmek için mesajdaki **Geri al**'a dokunun.
- Bir widget'ın ayarlarını değiştirmek için ona dokunun.

## Widget ayarları {#widget-settings}

Ayarlarını açmak için düzenleyicide bir widget'a dokunun. Widget'a göre şunları ayarlayabilirsiniz:

| Ayar | Nerede geçerli |
|---|---|
| **Tür** | Metrik widget'ları: beş sayı stilinden biri, **Gösterge**, **Grafik** ya da **Durum**. **Birleşik** kutucuklar: hangi ölçümler |
| **Isıtma ve soğutma** | **Sıcaklık** birleşik kutucuğu: her prizin ne olduğu ya da **Gösterilmiyor** |
| Dozaj kafaları | **Dozaj** kutucuğu: sıralamak için sürükleyin, gizlemek için kafayı kapatın |
| **Parametre** | Metrik widget'ları: hangi parametreyi gösterdiği |
| Priz ya da cihaz | Priz ve ekipman kutucukları: hangisini gösterdiği |
| **Kalanı şu şekilde göster** | Dozaj pompası kutucukları: **Gün** ya da **Mililitre (mL)** |
| **Genişlik** | **1×** ya da **2×**. **Birleşik** ve **Dozaj** kutucukları pano kadar geniş olabilir, kamera da **3×**'e kadar. Grafik ve birleşik kutucuklar en az 2 genişliktedir |
| **Yükseklik** | Her widget: **1×** ya da **2×** |
| **Zaman aralığı** | Grafik: 1 sa, 6 sa, 24 sa, 7 g, 30 g ya da 1 y |

Ayarları saklamak için **Bitti**'ye, widget'ı çıkarmak için **Kaldır**'a dokunun.

Bir widget'ın kendine ait etiketi, kaynağı ya da aralığı yoktur. Uyarı aralığı akvaryumun uyarı eşiklerinden gelir: panoda widget'a uzun basın ya da [Uyarılar ve eşikler](/help/mobile-alerts) sayfasına bakın. Bir parametrenin hangi kaynağı izleyeceği her akvaryum için [Parametre Eşlemesi](/help/mobile-probes) içinde ayarlanır.

## Hazır düzenler {#starter-layouts}

Izgaranın altındaki **Hazır düzenler**'e dokunun, **Genel bakış**, **Su kimyası** ya da **Sade** seçin, sonra **Bu düzeni kullan**'a dokunun.

Ölçüm kutucuklarınızın yerini alır ve panoyu 2 sütuna ayarlar. Cihaz ve priz kutucuklarınız yeni kutucukların altında kalır. **Kaydet**'e dokunmadan hiçbir şey saklanmaz.

## Bölümler {#dashboard-sections}

Düzenleyicinin en üstündeki **Bölümler** altında **Bugün**, **Parametreler** ve **Bu akvaryum için daha fazlası** bölümlerini sürükleyerek sıralayabilir, bir bölümü kapatarak gizleyebilirsiniz. **Kameralar** da listededir. **Bu akvaryum için daha fazlası** taşınabilir ama kapatılamaz. Günlüğünüze, canlılarınıza, bakıma ve daha fazlasına giden yol budur.

## Kaydetme {#saving}

Düzeni saklamak için **Kaydet**'e dokunun. Değişikliklerinizden vazgeçmek için kapatma simgesine dokunun. Bir şeyi değiştirdiyseniz Cora **Değişiklikler atılsın mı?** diye sorar. **At**'a ya da geri dönmek için **Düzenlemeye devam et**'e dokunun.

Bir panonun kaydedilebilmesi için en az bir kutucuğu olmalıdır. Telefon düzenleyicisinde kayıtlı tasarım yoktur. Ölçümler, geçmiş ve günlük kayıtları düzenden ayrı saklanır, bu yüzden bir panoyu düzenlemek onları asla kaybettirmez.

## Cora Max panosunu düzenleme {#editing-the-cora-max-dashboard}

Cora Max panosunu ayrı olarak, akvaryumun kartındaki **Cihazlar →** Cora Max'iniz **→ Pano düzeni** yolundan düzenlersiniz. Kaymayan sabit bir ızgara kullanır ve siz **Kaydet ve Yayınla**'ya dokunana kadar Cora Max'e hiçbir şey ulaşmaz.

O düzenleyici Meross prizlerinizi de adıyla listeler. Cora Max'te kutucuk adı, **Açık** ya da **Kapalı** durumunu, bir sonraki zamanlamayı ve prizin zamanlamaları için bir düğme gösterir. [Cora Max panosunu düzenleme](/help/max-dashboard-editing) sayfasına bakın.

Bu düzenleyicide telefon panosunda olmayan üç ek özellik vardır:

- **Panolarım**, hesabınızda en fazla 30 kayıtlı tasarım tutar. Hesaptaki her Cora Max bunlardan birini yükleyebilir. Hedefin dolduramayacağı kutucuklar, yüklemeden önce **Geride kalanlar:** altında listelenir.
- **Şablonlar**, **Pano şablonları**'nı açar: **Genel bakış**, **Ekipman**, **Kamera** (akvaryumda kamera varsa) ve **Parametreler**. Her planda açıktır ve yapay zeka kullanmaz.

- **Yapay zeka ile tasarla**, ücretli bir planda ya da deneme süresinde, akvaryumun bildirdiği ve bağladığı şeylerden komple bir düzen önerir. Her akvaryum için günde 5 tasarım yapabilirsiniz.

Her birinin nasıl çalıştığı [Cora Max panosunu düzenleme](/help/max-dashboard-editing) sayfasında.
