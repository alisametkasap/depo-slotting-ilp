# Yedek Parça Deposunda Kapasite Planlaması ve Trafik-Güvenlik Kısıtlı Slotting (ILP)

Bu depo, "Bir Endüstriyel Yedek Parça Dağıtım Deposunda Kapasite Planlaması, Malzeme Taşıma
Ekipmanı Seçimi ve Trafik-Güvenlik Kısıtlı Ürün Yerleştirme (Slotting) Optimizasyonu"
makalesindeki tüm sayısal sonuçları yeniden üretir.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/alisametkasap/depo-slotting-ilp/blob/main/depo_slotting_colab.ipynb)

> **Not:** Veri **sentetiktir**. 1.200 m² alana, 30 SKU'ya ve makaledeki ABC yapısına
> (A: 6 SKU / 172, B: 9 SKU / 57, C: 15 SKU / 21 palet/gün) kalibre edilmiş örnek bir depoyu
> temsil eder. Gerçek bir işletmeyi göstermez. Ekonomik parametreler varsayımdır.

## Neler yapar?

1. Depo geometrisi (6 koridor, 96 raf modülü, reach truck düzeni) ve sentetik veri üretimi
2. Senaryolar: S1 rastgele (1.000 Monte Carlo), sınıf-bazlı ABC, S2 kısıtsız COI, S3 dengeli ve güvenli ILP
3. T_max taraması (Pareto), talep belirsizliği altında dayanıklılık, hız duyarlılığı
4. Dikey (kat) slotting: seyahat + kaldırma süresi modeli
5. Ekipman alternatifleri (kapasite hesabı + TOPSIS)
6. Ekonomik analiz (NPV, geri ödeme, duyarlılık)
7. Kesikli-olay simülasyonu (SimPy) ile koridor tıkanıklığı doğrulaması
8. Tüm tablo ve şekilleri `ciktilar/` klasörüne kaydeder

## Çalıştırma

**Colab (önerilen):** Yukarıdaki "Open in Colab" düğmesine tıkla, ardından
*Çalışma zamanı → Tümünü çalıştır*. Süre yaklaşık 3 dakikadır.

**Yerel:**
```bash
pip install -r requirements.txt
jupyter notebook depo_slotting_colab.ipynb
```

Gereksinimler: Python 3.9+, SciPy 1.9+ (`scipy.optimize.milp` için, çözücü HiGHS).

## Çıktılar (`ciktilar/`)

| Dosya | İçerik |
|---|---|
| `sonuclar.xlsx` | Ek-1 veri seti, senaryo tabloları, Pareto, dayanıklılık, dikey slotting, TOPSIS, ekonomi, simülasyon |
| `sekil1_abc_pareto.png` … `sekil6_simulasyon.png` | Makaledeki Şekil 1–6 |
| `makale_ozeti.txt` | Ana sonuçların kısa özeti |

## Tekrarlanabilirlik

- Rastgele tohum: `SEED = 42` (defterde 1. parametre hücresinde). Aynı tohumla sonuçlar aynıdır.
- Tohumu veya `TMAX`, `V`, `VL`, `T_FIX` ve `ECO` parametrelerini değiştirerek farklı
  senaryoları deneyebilirsin. Kendi verini kullanmak için `make_data()` fonksiyonunu
  (`Hareket_f`, `Modul_s` sütunları) kendi tablonla değiştir.

## Varsayımlar ve sınırlılıklar

- Tek komutlu çevrim (kapıdan modüle gidiş-dönüş) ve tek kapı varsayılmıştır.
- Kaldırma hızı (0,40 m/s), sabit süre (40 sn) ve ekonomik parametreler varsayımdır.
- Sipariş toplama rotalaması, yangın yönetmelikleri ve raf yük sınırları kapsam dışıdır.

## Atıf

Makaleye atıf yapmak için: *Yazar (2026). Bir endüstriyel yedek parça dağıtım deposunda ...*
(Zenodo DOI eklendiğinde buraya yazılacaktır.)

## Lisans

MIT
