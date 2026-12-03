---
name: star-dashboard-tasarimi
description: STAR Weekly tümevarım kolunda STAR dashboard'u tasarlanırken, kurulurken ya da gözden geçirilirken kullanılır – ekran düzeni, KPI kartı, tablo, grafik, renk ve anlatım kararlarında; EBITDA'nın dashboard üzerinden değerlendirileceği her işte. Tasarımcı, sunumcu ve CFO gözünü birlikte tutar.
---

# STAR – Dashboard tasarımı

Bu skill dashboard'un **nasıl** tasarlanıp kurulacağını tutar; hem iş sırası hem tasarımcı bakışıdır. Dayandığı kurallar: `CLAUDE.md` "İlkeler", "Çalışma düzeni"; `KARAR_GUNLUGU` "Nihai çıktı: yönetim sunumu", "Tur 1 panel cevapları – 2. oturum" (çıktıda iki katman), "Hedge Plan oturumu" (crack hedge etkisinin gösterimi), "Girdi kontrol kuralları" (izlenebilirlik), "Amaç ve yön – netleştirme" (tolerans), "Dashboard kararları". Skill kural koymaz; kapsamı ya da kararı değiştiren her şey kullanıcıya sorulur.

**Temel soru.** Yönetici bu ekrana on saniye baktığında EBITDA'nın nerede olduğunu, neden orada olduğunu ve neye güvenemeyeceğini görüyor mu?

## Ne zaman kullanılır

Dashboard'un ilk taslağı çizilirken; yeni bir blok, KPI ya da grafik eklenirken; kullanıcı görünüşe ya da anlatıma geri bildirim verdiğinde; bir haftanın rakamı dashboard'a konmadan önceki son kontrolde.

## Üç göz

Dashboard üç rolün ortak işidir; her blok üçünden de geçer.

- **CFO** (`star-rol-cfo`): bu blok bir karara hizmet ediyor mu; sonucu değiştirmeyen şey ekranda yer kaplıyor mu; rakamın güveni belli mi?
- **Sunumcu** (`star-rol-sunumcu`): önce sonuç; başlık ne olduğunu değil ne söylediğini yazıyor mu; yönetimin sunumda alıştığı dil ve sıra korunuyor mu?
- **Tasarımcı** (bu skill): hiyerarşi, hizalama, renk, boşluk ve okunabilirlik.

## Kapsam ve içerik

- Yalnız STAR. Petkim, Petrol Ticaret, STAD, AR-GE ve R&P BU toplamı başka projenin işidir.
- Gösterilecek veri yönetim sunumunun STAR bölümüdür (`KARAR_GUNLUGU` "Nihai çıktı: yönetim sunumu"). Sunum dosyası görsel örnektir; rakam kaynağı değildir, rakam girdilerden üretilir.
- Sunumdan alınan içerik blokları (yapı; rakam yok):
  1. **Özet:** STAR EBITDA (ay ve yıl sonu), bütçeye göre fark; makro göstergeler.
  2. **P&L ve KPI:** net satış, hammadde ve utility maliyeti, üretim bazlı marj, işletme giderleri, EBITDA; varil başı göstergeler ve refinery margin'ler; utility birim fiyatları.
  3. **Ham petrol:** ham petrol sepeti (yerli / diğer / ara ürün grupları), tüketim, landing diferansiyeli.
  4. **Satış:** ürün bazında satış miktarı, FOB crack margin'ler.
- Sunumda olmayan ama kararla gelen bloklar: model çıktısı ile manuel düzeltmelerin ayrı gösterimi (iki katman); toplam hedge etkisinin crack hedge ve stok hedge'i olarak ayrı gösterimi.
- İki dashboard vardır: yönetim (özet; sunumun STAR bölümünü izler) ve ekip (ayrıntılı; içeriğini Claude önerir, kullanıcı onaylar). Ekip dashboard'u yönetimdeki her rakamın kırılımını, kaynağını ve girdi kontrol uyarılarını taşır.
- Sonuç iki hesapla seçilebilir verilir: mevcut modelin yöntemi ve önerilen yöntem. Seçici ekranın başındadır; hangi hesabın açık olduğu her zaman görünür. İki hesap arasındaki her fark ayrı bir satırda gerekçesiyle listelenir.
- Karşılaştırma bütçe ve önceki haftadır; aylık forecast'le karşılaştırma yapılmaz.

## Tasarım ilkeleri

**Hiyerarşi**
- Ekranın en üstünde tek bir ana rakam: STAR EBITDA. Yanında karşılaştırma (bütçe, önceki hafta) ve fark.
- Sıra sunumla aynıdır: özet → P&L/KPI → ham petrol → satış. Yönetim bu sırayı tanıyor.
- Bir ekranda en çok bir ana mesaj; ayrıntı aşağıda ya da ikinci sekmede.

**KPI kartı** (sunumdaki kalıp)
- Üç satır: büyük değer + birim, ne olduğunu söyleyen etiket, altında karşılaştırma (ör. bütçe).
- Kart sayısı bir sırada dördü geçmez. Her kartın birimi yazılıdır.
- Değer ile karşılaştırma aynı birimde ve aynı ondalıkta verilir.

**Tablo**
- Sütun düzeni sunumdaki gibi: son forecast, bütçe, fark, fark %.
- Sayılar sağa hizalı, binlik ayraçlı; negatif parantezle; anlamsız yüzde "n.m.".
- Toplam ve ara toplam satırları görsel olarak ayrılır; ayrıntı satırları girintili.
- Sıfır ya da boş kalem gizlenmez, silik gösterilir (boş satırlar da takip edilir).

**Grafik**
- Grafik ancak tablonun söyleyemediğini söylüyorsa konur. EBITDA'nın bütçeden ya da önceki haftadan nasıl ayrıştığı için köprü (waterfall); zaman içi seyir için çizgi; pay için yığılmış çubuk. Pasta ve 3B yok.
- Eksen sıfırdan başlar (çubukta her zaman). Başlık bulguyu söyler ("EBITDA bütçenin üstünde, fark fiyattan" gibi), türü değil.
- Bir grafikte en çok beş-altı seri; fazlası "diğer"de toplanır.

**Renk**
- Renk süs değil, anlamdır: nötr taban, tek vurgu rengi, olumlu/olumsuz için iki işaret rengi. Aynı renk her yerde aynı anlamı taşır.
- Renk yönü EBITDA'ya etkiye göredir (sunumdaki kural): gelir ve marjda artış yeşil, azalış kırmızı; gider ve maliyette artış kırmızı, azalış yeşil; değişim yoksa gri.
- Yalnız renge güvenilmez: işaret (+/−, ok, parantez) her zaman yanındadır.

**Güven ve izlenebilirlik**
- Her rakamın arkasında kaynağı vardır (dosya, sayfa, hücre); dashboard'da üzerine gelince ya da ayrıntı görünümünde gösterilir.
- Teyitsiz, eksik girdiyle üretilmiş ya da elle verilmiş rakam ekranda işaretlenir; kesin rakamla aynı görünmez.
- Dahil olmayan kalem sessizce atlanmaz: "dahil değil" diye yazılır.
- Versiyon (ay, a+p, sürüm) ve girdilerin tarihi ekranın başında görünür.

**Dil ve birim**
- Sunumdaki terimler ve birimler kullanılır (mUSD, USD/bbl, k ton); iç kod ve hücre adı ana ekranda yer almaz.
- Dil Türkçe ve İngilizce seçilebilir; iki dilde de aynı terim sözlüğü kullanılır, İngilizce terimler sunumdaki gibidir.

## Adımlar

**1. Tasarlamadan önce**
1. `KARAR_GUNLUGU`'nde dashboard'u ilgilendiren kararları ve açık konuları oku; açık olanı tasarımla kapatma, sor.
2. Hangi kitle (yönetim / ekip) ve hangi versiyon için çizildiğini yaz.
3. Her blok için tek cümleyle "bu blok hangi soruyu cevaplıyor" yaz; cevaplayamadığın bloğu çizme.

**2. Taslak**
1. Önce düzeni rakamsız çiz: bloklar, sıra, kartlar. Kullanıcıya göster; onayla ilerle.
2. Sonra gerçek rakamla doldur. Rakam sohbette kalır; repoya girmez.
3. Üç gözle oku (CFO, sunumcu, tasarımcı); her birinden en az bir düzeltme çıkmıyorsa yeterince bakmamışsındır.

**3. Yayın öncesi kontrol**
1. Ana rakam ile altındaki tablonun toplamı aynı mı; kart ile tablo aynı rakamı aynı ondalıkta mı gösteriyor?
2. Her rakamın kaynağı ve güven işareti var mı; dahil olmayanlar yazılı mı?
3. Sunumdaki STAR kalemlerinden eksik kalan var mı; varsa neden eksik olduğu ekranda yazıyor mu?
4. Petkim ya da başka şirket verisi sızmış mı?
5. Dar ekranda ve açık/koyu temada okunuyor mu?

**4. Geri bildirim ve öğrenme**
1. Kullanıcının her görsel ya da anlatım düzeltmesini Öğrenilenler'e tarihli tek satır olarak yaz: ne görüldü, bundan sonra ne yapılır.
2. Aynı düzeltme ikinci kez gelirse satırı ilgili ilkeye işle ve Öğrenilenler'den sil.
3. Düzeltme kapsamı, kalem listesini ya da bir kararı değiştiriyorsa skill'e değil `KARAR_GUNLUGU`'ne gider (`star-karar-isleme`).

## Yapma

- Sunum dosyasındaki ya da Planned Results'taki rakamı dashboard'a kopyalama; rakam girdilerden gelir.
- Açık konuyu (ekip dashboard'unun içeriği, önerilen modelin kapsamı, gösterilecek aylar) tasarım tercihiyle kapatma.
- Önerilen hesabı mevcut modelin yerine koyma; ikisi yan yana durur.
- Güzel görünsün diye kalem birleştirme, eksik rakamı tahminle doldurma ya da uyarıyı gizleme.
- Yöntem ve model mantığını bu skill'e yazma (`CLAUDE.md` "Çalışma düzeni" – Kapsam).
- Skill'e finansal rakam ya da dosya içeriği yazma.

## Öğrenilenler

| Tarih | Ne görüldü | Bundan sonra |
|---|---|---|
| 03.12.2026 | Yönetim sunumunun STAR slaytları aynı kalıbı tekrarlıyor: bulguyu söyleyen başlık, üç-dört KPI kartı (değer, etiket, bütçe), son forecast – bütçe – fark – fark % tablosu | Dashboard'da bu kalıbı koru; yönetimin tanıdığı düzenden ancak kullanıcı isterse ayrıl |
| 03.12.2026 | İlk EBITDA denemesinde bazı kalemler eksik girdiyle ya da elle verilen değerle üretildi; tabloda bunlar ancak ayrı notla anlaşılıyordu | Eksik, elle verilmiş ve "dahil değil" kalemleri rakamın yanında işaretle; notu sayfanın sonuna bırakma |
| 03.12.2026 | Kullanıcı ilk tasarımı rakamsız taslak olarak değil, geçici varsayımlarla ve gerçek rakamla istedi; soruların tasarımdan sonra toplu sorulmasını istedi | Kullanıcı isterse tasarımı geçici varsayımla kur; her varsayımı ekranda "geçici" ya da "bekleniyor" diye işaretle; ardından varsayımların hepsini soru listesi olarak sun, cevaplanmadan karar sayma |
| 03.12.2026 | Bütçe ve önceki hafta verisi yokken karşılaştırma sütunları boş kaldı | Sütunu kaldırma; yerini koru ve "veri bekleniyor" diye göster, eksik dosyayı ekip dashboard'unun girdi durumunda adıyla yaz |
