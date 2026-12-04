# Tümevarım – devir belgesi (04.12.2026)

Kapanış kararı: `KARAR_GUNLUGU.md` "Kapanış (04.12.2026)". Bu belge içerik taşımaz; neyin nerede durduğunu, teyit düzeyini ve Star-weekly'deki karşılığını gösterir. Rakam yoktur. İçerik silinmez; aktarım bu arşivden yapılır.

## 1. Kalemler

| Kalem | Nerede | Teyit düzeyi | Star-weekly karşılığı | Sıradaki adım |
|---|---|---|---|---|
| Girdi listesi (A–G bölümleri) | `GIRDI_LISTESI.md` | 2 doğrulanmış kart · 18 analiz edildi, kart bekliyor · 11 dosya bekleniyor · 20 kapsam kararı bekliyor | intake rolleri | Aşağıdaki sıra (§2) |
| Dört kart | `dosyalar/` | `Hedge_Plan.md`, `STAR_Budget_Forecast.md`: dosyayla doğrulandı (Kasım 2026 Planned) · `STAR_Ay_2026_a__p.md`, `Budget_Calc.md`: teyitsiz | `docs/input_signatures.yaml` (yapı var, anlam yok) | Teyitsiz iki kartın dosyayla doğrulanması |
| Toplantı ve oturum kararları | `KARAR_GUNLUGU.md` "Yürürlükteki kararlar" (20.11–04.12) | çoğu anlatım; Hedge Plan kısmı dosyayla | `docs/decisions.md`; toplantı notu için önerilen `docs/toplanti/` | Dört sınıfa ayırma (iki tarafta aynı / yalnız burada / yalnız orada / çelişkili) |
| Açık konular | `KARAR_GUNLUGU.md` "Açık konular" (31 kayıt) | açık | ortak soru kaydı | §3'teki eşlemeyle kimlik verilmesi |
| Aktarım notları | `KARAR_GUNLUGU.md` "Birleşmede aktarılacaklar" (20 not) | anlatım | karar defteri ve mimari notları | Soru değildir; tek tek değerlendirme |
| Hedge Plan soru paneli | https://claude.ai/artifact/SRFH7bvsj9C1Zi67CSHXGe (26 soru) | cevapsız | §4'teki eşleme | Tek soru listesinde birleştirme |
| Karar paneli | https://claude.ai/artifact/JkFGweMphKzu8kyqD1od9n | ilk tur onaylı; ikinci tur ve toplantı bölümü cevapsız | Star-weekly karar defteri (ilk tur kararları) | Bakım Star-weekly'de (§5) |
| Pano tasarım kuralları | `skills/star-dashboard-tasarimi/SKILL.md` | 03.12 kararları ve dört "öğrenilen" | pano kararları | Kabul listesi olarak kullanım |
| Yordamlar | `skills/` (5 iş, 9 rol) | etkisi ölçülmedi | `.claude/skills` | Arşivde kalır |
| Gece denetimi ve dört taraflı değerlendirme | Star-weekly Issue #11 ve #14 | bulgu ve öneri; insan onayı değil | aynı kayıtlar | — |

## 2. Sıra (kaybolmaması gereken)

Sıradaki girdi `GIRDI_LISTESI.md` F1 tablosunun kendi sırasıdır: F1.1 haftalık dosya (kartı var, teyitsiz) → F1.2 Ekim sonu stok → F1.3 stok etkisi dosyası (yöntemi tanıtılmadı) → F1.4 … F1.10.

## 3. Açık konuların tekil eşlemesi

Numara, `KARAR_GUNLUGU.md` "Açık konular" listesindeki sıradır (04.12.2026 hâli). SQ / TQ: karar panelindeki kimlikler. TQ-23 Star-weekly'nin üçüncü tur taslağındaki kimliktir.

| # | Konu | Durum | Karşılık |
|---|---|---|---|
| 1 | Birleşme | Kapandı | Görev ayrımı ve kapanış kararları |
| 2 | Girdi paketinde ana model ve Results | Bağlı | TQ-05a; ilişkili SQ-14 (cevaplı) |
| 3 | Mevcut kanıtla çözülen 13 maddenin toplu onayı | **Kimliksiz** | Kaynak dosya devir paketinde yok |
| 4 | Tanıtılmayan girdiler | Bağlı | Hedge Plan paneli T1–T11 |
| 5 | Aylık Results'tan ne alınacağı | Bağlı (kısmen) | TQ-03a–e, TQ-05a |
| 6 | Sıfıra yakın kalem ve mutlak eşik | Bağlı | SQ-09b, TQ-05e |
| 7 | CAPEX sapması | Bağlı | TQ-23, TQ-04b |
| 8 | Open Trades dosyası | **Kontrol edilecek** | Girdi listesi A19'da "doğrulandı" yazıyor; kayıt eskimiş olabilir |
| 9 | Açılış stoğunda Eylül sonu satırları | **Kimliksiz** | İlişkili TQ-01 (cevaplı) |
| 10 | Tur 1 panelinde açık kalanlar | Bağlı | TQ-17, TQ-13; kalanı Hedge Plan panelinde |
| 11 | Ara dönem örneği | Bağlı | TQ-14; girdi F1.1 (örnek dosya bekleniyor) |
| 12 | Manuel etkilerin verisi | Bağlı | TQ-18 |
| 13 | Hedge Plan çıktısının biçimi | **Kimliksiz** | Kısmen Hedge Plan paneli H14 |
| 14 | Star-weekly ile eşleme | Kapandı | TQ-02, SQ-16 (cevaplı) |
| 15 | Sunumun STAR ara dosyası | Bağlı | TQ-21 |
| 16 | Sunum Excel'indeki bulgular | Soru değil | Bilgi notu |
| 17 | Hedge Plan oturumundan açık kalanlar | İşaret | Hedge Plan paneli |
| 18 | Planned model dosyasının kaydı | Bağlı | TQ-19 |
| 19 | Operational Availability ve hedge miktarı | Bağlı | TQ-12 |
| 20 | Crack revizyonunun girdisi | Bağlı | TQ-13 |
| 21 | Summary'deki roll notu | Bağlı | TQ-15 |
| 22 | Ekip dashboard'unun içeriği | Taşındı | Pano Star-weekly'de |
| 23 | Önerilen modelin kapsamı | Bağlı | TQ-05f |
| 24 | Stok hesaplaması | Bağlı | TQ-11; girdi F1.2, F1.3 |
| 25 | Ortak karar ve soru kaydı | İşaret | Star-weekly koordinasyon kaydı |
| 26 | Geçici varsayım kuralının başlangıcı | Düştü | Kapanışla konusu kalmadı |
| 27 | Hedge Plan paneli K6 | İşaret | SQ-01 |
| 28 | Panel 2. tur | İşaret | Karar paneli |
| 29 | Capex kapsamı | İşaret | TQ-04b |
| 30 | STAR ekiplerine sorulacaklar | İşaret | Karar paneli, toplantı bölümü |
| 31 | Birleşmede aktarılacaklar | Soru değil | 20 aktarım notu |

Özet: 15 kayıt mevcut soru kimliklerine bağlı · 6 kayıt panellere işaret · 4 kayıt kapandı, taşındı ya da düştü · 3 kaydın kimliği yok (3, 9, 13) · 1 kayıt kontrol edilecek (8) · 2 kayıt soru değil (16, 31). Sayılar toplanarak tamamlanma ölçülmez; tekil soru sayısı ortak kayıtta kimlik verilince belli olur.

## 4. Hedge Plan paneli → karar paneli kimlikleri

| Hedge Plan paneli | Karar paneli |
|---|---|
| T3 | TQ-11 |
| H16, T9 | TQ-12 |
| H5, H17 | TQ-13 |
| H19, H20b | TQ-15 |
| C2a, C2c | TQ-17 |
| T4 | TQ-18 |
| K6 | SQ-01 |
| K1, K3, K4, K5, K7, H14, H18, T1, T2, T5, T6, T7, T8, T10, T11 | yok (15 soru) |

Soru metinleri panelin kendisindedir. Panel kaydında cevap yoktur (04.12.2026).

## 5. Karar paneli – durum ve bakım notu

- İlk tur 04.12.2026'da girildi (25 soru) ve aynı gün sohbette onaylandı. İkinci turda (16 soru) ve toplantı bölümünde (14 soru) cevap yoktur (04.12.2026 12:32).
- Sayfa kimliği `8fb522f3-7950-4699-8560-2d8b416442bd`; devir anındaki canlı sürüm `1796361690-1e74`.
- Cevaplar sayfanın veri alanında `cevaplar` koleksiyonunda soru kimliğiyle tutulur; çok parçalı soruda `<kimlik>-<parça>`, notta `<kimlik>_not`.
- Yeni tur eklemek: `GROUPS`'a bir satır, `WHEN`'e etiket, `Q`'ya sorular. Toplantı tipi soru `g:"toplanti"` ile üç sabit seçenek alır.
- Mevcut soru kimliği değiştirilmez; cevap kimliğe bağlıdır. Yeniden sorulan soru yeni kimlik alır (ör. TQ-07 → TQ-07b).
- Bakım Star-weekly'dedir; Tümevarım panele yazmaz.

## 6. Zamanlanmış görevler

Bu projenin oturumuna bağlı dokuz tek seferlik görevin hepsi tetiklendi; etkin görev yoktur (04.12.2026 12:32 ve 12:48 sorguları).

## 7. Kalanlar

- **Kullanıcıda:** reponun gizli yapılıp arşivlenmesi (repo bu belge yazılırken herkese açıktır); karar panelinin ikinci turu.
- **Star-weekly'de:** kartların, toplantı kararlarının ve açık soruların aktarımı; kalan girdilerin tanıtımı (§2'deki sırayla).
- **Yarım kalan, devredilen işler:** ay başı versiyonunun eksik girdi kuralları (TQ-02; başlanmadı) · ekip sorularının tek listesi (eşleme §3 ve §4'te; metinler panellerde) · kimliği olmayan üç açık konu (3, 9, 13) ve 8 numaralı kaydın kontrolü · teyitsiz iki kart.
