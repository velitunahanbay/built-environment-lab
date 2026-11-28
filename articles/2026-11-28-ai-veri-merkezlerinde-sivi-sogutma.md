# AI Veri Merkezlerinde Asıl Soru Artık "Sıvı Soğutma mı?" Değil

Bir AI rafı, artık on beş normal raf kadar elektrik tüketiyor.

NVIDIA GB200 NVL72 rafı yaklaşık 120–132 kW çekiyor; ortalama bir
kurumsal raf ise 8 kW civarında. Hava soğutma, raf başına kabaca
30–40 kW'ta fiziksel sınırına dayanıyor. Yani AI salonunda soru
"sıvı soğutmaya geçelim mi?" değil; "hangisini, nasıl kuralım?"

## İki yol var — ve biri açık ara önde

**Doğrudan çipe (direct-to-chip):** Soğutucu, CPU/GPU üzerindeki
soğuk plakalardan geçiyor. 2026'da sıvı soğutma pazarının yaklaşık
%55'i bu yöntemde; Schneider Electric'e göre önümüzdeki 5–10 yılın
varsayılan tercihi de bu.

**Daldırma (immersion):** Sunucular dielektrik sıvıya batırılıyor,
kısmi PUE 1,01'e kadar iniyor. Ama kurulumların %10'undan azında
kullanılıyor — tank, güçlendirilmiş döşeme, drenaj ve kaldırma
ekipmanı istediği için daha çok sıfırdan, raf başına ~150 kW üzeri
kurulumlara uyuyor.

Goldman Sachs'ın tahmini net: 2024'te %15 olan sıvı soğutmalı AI
sunucu oranı, 2026 sonuna kadar %76'ya çıkacak.

## CEO için mesele teknik değil, ekonomik

Aynı GB200 rafını havadan (PUE 1,56) doğrudan çipe sıvı soğutmaya
(PUE 1,10) geçirmek, kWh başına 0,10–0,15 dolarla yılda raf başına
yaklaşık 53.000–80.000 dolar elektrik tasarrufu demek. Pazar da bunu
fiyatlıyor: 2026'da 6–8,5 milyar dolar olan sıvı soğutma pazarı,
2034'e kadar 45–60 milyar dolara çıkması bekleniyor.

Tedarik zinciri de aynı sonuca varmış durumda: Ecolab, CoolIT Systems'ı
yaklaşık 4,75 milyar dolara alıyor; Trane, Mart 2026'da LiquidStack
alımını tamamladı; Schneider Electric, Motivair'in %75'ini yaklaşık
850 milyon dolara aldı. NVIDIA'nın Ocak 2026'da CES'te tanıttığı
Vera Rubin platformu ise %100 sıvı soğutmalı ve 45 °C giriş suyuyla
çalışıyor — uygun iklimde soğutma grubuna (chiller) hiç gerek kalmıyor.

## Sahada karar verirken üç kontrol

1. **Sıvıyı ilk günden tasarla.** Doğrudan çip, mevcut soğuk su
   tesisatına satır satır eklenebilir; daldırma sonradan eklenmez.
2. **Sadece soğutmaya değil, yapıya bak.** AI rafları 1.300 kg'ı
   aşıyor; Schneider Electric White Paper 110, 2.270 kg üzeri raf
   ve 3.000 kg üzeri döşeme taşıma kapasitesi öneriyor.
3. **Isıyı atık değil, varlık say.** Sıvı devreleri yüksek kaliteli
   atık ısı veriyor — bölgesel ısıtma ya da yakın binalar için
   gerçek bir gelir ve sürdürülebilirlik kaldıracı. Türkiye'nin
   ılıman ikliminde de geçerli.

Ve bir gerçek daha: 100 MW–1 GW ölçeğinde, hesaplamanın nerede
kurulacağına hızlandırıcı modeli değil, şebeke bağlantısı ve
trafo kapasitesi karar veriyor.

## Son söz

Veri merkezi artık bir bina işi değil; bir enerji, ısı ve şebeke
işi. Bunu ilk günden böyle tasarlayan kazanır; sonradan yamayan
hem parayı hem zamanı kaybeder.

Siz AI yükü için tesis planlarken ilk baktığınız sayı hangisi —
raf başına kW mı, PUE mi, şebeke kapasitesi mi?

---

*Bu yazı, 27 Kasım 2026 tarihli araştırma notundan türetilmiştir:
[Liquid Cooling for AI Data Centers: Direct-to-Chip vs. Immersion](../notes/2026-11-27-liquid-cooling-ai-data-centers.md)*

*Kaynaklar: Build.inc (Direct-to-Chip Liquid Cooling for Data Centers), Meticulous Research (Liquid and Immersion Cooling Market Outlook 2026–2034), Axis Intelligence (Data Center Liquid Cooling Statistics 2026), Michael Bommarito (Rack Density Evolution), BlackForge Data Centers.*
