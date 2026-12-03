# Hedge Plan

## Dosya adı ve sürümü/dönemi
- Standart ad: `Hedge_Plan_2026_0_30 Forecast_<Ay> Planned`. Başka adla gelirse (ör. Kasım 2026 Planned modelinin bağlı olduğu `Hedge Plan 2026 10 2  Forecast_November Planned`; ad içinde çift boşluk var) uyarılır; dosya yine içerikten tanınır.
- Doğrulanan sürüm: Kasım 2026 Planned (10+2 aylık baz).

## Kaynak
- Ticaret ekibi hazırlıyor. (Önceki kartta "finans ekibinin kendi süreci" yazıyordu; 25.11.2026'da düzeltildi.)

## Sıklık
- Haftalık.

## Yapı
- Görünür sayfalar: **Summary**, **ULSD_Hedge Calculation**, **Jet_Hedge Calculation** ve son iki tarihli işlem sayfası (adı `ggaayyyy`).
- Gizli sayfalar: eski tarihli işlem sayfaları, **VGO_Hedge Calculation**, **Crude_Hedge Calculation**.
- Hesap sayfalarında aylar sütunlarda (Ocak = C … Aralık = N; Kasım = M).
- Summary'de aylık hedge tutarları, önceki versiyon sütunu ve fark sütunu var.

## Anahtar alanlar ve diğer dosyalarla eşleşmesi
- Dayandığı girdiler (Kasım 2026 Planned dosyasının bağlantılarından; ayrıntıları ayrıca konuşulacak):
  - LP model: ULSD ve Jet efektif fiyatları hedgesiz fiyat olarak.
  - STAR EBITDA Crack Margin Effect: forecast crack olarak "güncel crack" (Daily Prices and Ratios dosyasının son 5 kotasyonunun ortalaması).
  - Budget Calc: CIF-FOB farkı ve dönüşüm faktörü. Güncel sürüm kullanılmalı.
  - Tarihli işlem sayfaları: hedge crack, hedge miktarı, işlem MTM'leri. Kaynağı Ticaret'ten gelen Open Trades dosyası; güncel tarihli sayfa bu dosyanın birebir kopyası (25.11.2026'da doğrulandı).
  - CIF-FOB farkı Budget Calc'ta ton bazından dönüşüm faktörüyle varil bazına çevrilmiş olarak durur; Hedge Plan hazır değeri alır.
  - Ana model: kanal hacimleri. Girdilerden çalışırken hacimler LP'den alınır.

## Forecast'taki rolü
- **Hedef:** Hedge Plan, Claude'un girdilerden hazırlayacağı bir çıktı olacak. Bunun için gereken girdiler (Open Trades, LP, Daily Prices – güncel fiyatla ilerlenirse, Budget Calc ve diğerleri) öğrenilir. Verilen girdi güncel kabul edilir; Claude yine de kendisi teyit eder.
- Yalnız çalışılan ayın rakamı kullanılır; geçmiş ve gelecek aylara bakılmaz.
- Ana model ULSD Domestic-1–4 ile Jet Domestic-1, Domestic-2 ve Export'un ağırlıklı fiyatını buradan alır. Hesap girdilerden yapılır; hedgesiz fiyatın tabanı LP'deki fiyattır.
- **Crude Roll + Inventory Hedge ve Product Inventory Hedge:** İşlemlerin buy ve sell ayakları vardır; satış (sell) ayağı çalışılan aya düşen işlem çiftleri alınır ve iki ayağın toplam etkisi finansala yansıtılır. Kasım 2026 Planned örneğinde güncel tarihli sayfadaki ilgili satırlar (crude roll için dört satır, product için iki satır) Summary'nin aldığı satırlarla aynı.
- Kural: Summary'deki "Crude Roll + Inventory Hedge" tutarı COGS'a, "Product Inventory Hedge" tutarı gelire eklenir. Kasım 2026 Planned Financial Results bunun tersini yapıyor (crude roll gelire, product hedge COGS'a); bu fark bulgu olarak tutulur ve sonraki ay gözlemlenir. Crack hedge etkisi ayrıca eklenmez, fiyatın içindedir.
- **Üç hedge türü (01.12.2026):** Crude inventory hedge ve product inventory hedge'te Ticari Risk'in verdiği etki olduğu gibi alınır, yeniden hesaplanmaz. Crack hedge (ULSD ve Jet) ayrıca hesaplanır.
- **İşlem seçimi:** Sell (kapanış) ayı çalışılan aya eşit olan işlemler alınır; sabit satır numarası kullanılmaz (dosya büyüdükçe satırlar kayar).
  - Seçimi yalnız sell ayağının ayı belirler: sell ayağı çalışılan aya düşmeyen işlem alınmaz, buy ayağı çalışılan aya düşse bile. Çift bütün olarak alınır ya da dışarıda kalır; dışarıda kalan çift sell ayağının ayı çalışılırken alınır (KARAR_GUNLUGU "Hedge Plan oturumu" – H10, 03.12.2026 düzeltme).
- **Crack hedge hesabı (01.12.2026):**
  - Forecast crack FOB, hedge CIF bazındadır; forecast crack'e CIF-FOB farkı eklenerek aynı baza getirilir.
  - Hedge crack ve hedge miktarı Open Trades'teki ilgili çeyrek satırından alınır; çeyreklik miktar 3'e bölünür.
  - Aylık hedge'li miktar kanallara toplam satıştaki paylarıyla dağıtılır (Export dahil); dağıtılan toplam aylık hedge miktarına eşit olmalıdır. Hedgesiz miktar = toplam − hedge'li.
  - Hedge'li fiyat = LP fiyatı + (hedge crack − forecast crack) × dönüşüm faktörü. Modele kanal başına miktar ağırlıklı tek fiyat gider.
  - CIF-FOB farkı ve dönüşüm faktörü Hedge Plan'ın bağlı olduğu Budget Calc'tan alınır; LP'den alınmaz.
- **Crack revize edilirse (01.12.2026):** Yönetim yorumu ya da Daily Prices ile crack değişirse Crack Margin Effect ve buradaki forecast crack birlikte güncellenir, hedge yeniden hesaplanır. Böylece etki iki kez sayılmaz.
- **Gösterim:** Crack hedge etkisi fiyatın içindedir, Financial Results'a ayrıca eklenmez; toplam hedge etkisi özette crack hedge ve stok hedge'i olarak ayrı gösterilir.
- Summary sayfası çıktı olarak verilir (KARAR_GUNLUGU "Birleşmede aktarılacaklar"). Summary'deki "Ticari Risk'ten gelen hesaplama" tablosu bırakılan mutabakatın kalıntısıdır; çıktıya girmez.
- Hücre düzeyindeki model eşlemesi ve hedge hesabı bu kartta yok (bkz. KARAR_GUNLUGU "Birleşmede aktarılacaklar").

## Bilinen tuzaklar / temizlik adımları
- Genel girdi kontrol kuralları geçerli (KARAR_GUNLUGU "Girdi kontrol kuralları").
- ULSD Export (`ULSD_Hedge Calculation`!M47) ve Jet Domestic-3 (`Jet_Hedge Calculation`!M45) hedgesiz fiyat hücrelerine LP'den bağlantı yerine elle 0 yazılmış; hacim gelirse bu kanallar 0 fiyatla hesaplanır.
  - 01.12.2026: LP'de bu iki kanalın fiyatı da boş. Hacmi ve fiyatı olmayan kanal hesaplanmaz; hacim gelip fiyat gelmezse hata (KARAR_GUNLUGU "Girdi kontrol kuralları").
- Bulgu: Jet hesabındaki "ton başına fiyat artışı" dönüşüm faktörünü eski Budget Calc'tan (9+3) alıyor; güncel Budget Calc olmalı (ULSD aynı hesapta güncelini kullanıyor).
- Ana modelin sakladığı ULSD/Jet fiyatları bu dosyadaki değerlerle aynı değil (model, Hedge Plan'ın Budget Calc crack'iyle hesaplandığı haliyle kaydedilmiş; dosya sonra güncel crack'e geçmiş). Bu bağlantı güncelleme farkı şimdilik dikkate alınmaz; hesap girdilerden yapılır.
  - 01.12.2026: Financial Results'ın modelden okuduğu ULSD/Jet fiyatları ve gelir bu dosyanın güncel değerleriyle tutarlı. Eski kalan, bize verilen Planned model dosyasının kaydı (bkz. Açık sorular).
- Summary'deki önceki versiyon sütunu hesapta kullanılmaz; yalnız kıyas için getirilir.
- Hesap sayfalarında hedge crack ve hedge miktarı formülleri eski tarihli (gizli) bir işlem sayfasına bağlı kalmış; Kasım 2026 Planned'da değerler güncel sayfayla aynı. Değer her zaman en güncel Open Trades'ten alınır.
- Summary'de crude roll ve product inventory hedge satır aralıkları formüle elle yazılmış; kural satır değil sell ayıdır.
- Klasörde eski ve yeni hedge dosyası birlikte bulunabilir; yalnız güncel sürüm kullanılır (STAR ekibi eskileri gizleyecek).
- Başlık hataları (uyarı): Jet sayfasında CIF-FOB farkı ve crack satırlarının başlığında "ULSD" yazıyor; miktar tablosunun başlığı eski bazın adını taşıyor.
- Bulgu: Hedge dosyası hedge'li miktarı plan hacmine dağıtıyor; model satış hacmini Operational Availability katsayısıyla düşürüp ağırlıklı fiyatı bu hacme uyguluyor. Modelde hedge'li miktar katsayı kadar eksik kalıyor; fiyata gömülü crack hedge etkisi Summary'deki toplamdan o oranda küçük (bkz. Açık sorular).
- Summary'de crude roll satırının yanında "roll işlemleri çift sayım olmaması için alınmayabilir" anlamında eski bir not duruyor (bkz. Açık sorular).
- Financial Results'ın "model harici etkiler" dökümündeki Kasım "Hedge_1" ve "Hedge_2" satırları eski 9+3 Hedge Plan'ı okuyor; döküm verisi eski kalmış olabilir, güncellenmeli (bulgu).

## Açık sorular
*(STAR) = STAR ekibiyle cevaplanacak.*
- **Forecast crack'in varsayılan yöntemi (STAR, panel H5):** Yorum gelmediğinde güncel crack ayın gerçekleşen günlerinin ortalaması mı, ay sınırına bakmadan son 5 kotasyon mu? Kasım 2026 Planned'da ikisi aynı günlere denk geliyor. (Hangi crack'in gireceği sorusu 01.12.2026'da kapandı: güncel crack.)
- **Crack revizyonunun girdisi (STAR):** Yönetim yorumu geldiğinde yeni crack hangi biçimde verilecek: ürün bazında değer, güncellenmiş Crack Margin Effect ya da Daily Prices'tan hesap?
- **Operational Availability ve hedge miktarı (STAR):** Hedge'li miktar sözleşme miktarı olarak tam mı uygulanmalı, yoksa modeldeki haliyle katsayı kadar eksik kalması kabul mü? H. Aközek test edecek.
- **Summary'deki roll notu (STAR):** Not geçerli mi; roll işlemleri alınmaya devam mı?
- **Eş buy ayağının bulunması (STAR):** Sell ayağı çalışılan aya düşen işlemin buy ayağı aynı işlem tarihi, karşı taraf ve miktarla mı bulunur? (Çiftin alınıp alınmayacağı sorusu 03.12.2026'da kapandı: KARAR_GUNLUGU "Hedge Plan oturumu" – H10.)
- **Planned model dosyasının kaydı:** Karşılaştırma Financial Results'a göre mi yapılacak; modelin son kaydı gönderilecek mi?
- **Hedge Plan çıktısının biçimi:** Toplam hedge etkisi crack ve stok hedge'i olarak ayrı gösterilecek (01.12.2026). Açık kalan: hangi aylar gösterilecek (panel H14), önceki versiyonla kıyas, LP fiyatlı ve güncel crack'li sonucun yan yana verilmesi. `star-weekly` kolundaki hedge plan sayfasıyla birlikte karar verilecek.

## Tanıtım tarihi
- 11.11.2026 (Akın-Weekly Star'da). Bu repoya devir: 20.11.2026. Dosyayla doğrulama: 20.11.2026 (Kasım 2026 Planned). Tur 1 panel cevapları: 23.11.2026 ve 25.11.2026. Hedge Plan oturumu (STAR ekibinin anlatımı): 01.12.2026.
