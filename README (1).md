# Çoklu Görüntü Dönüşümü ve Adaptif Özellik Füzyonu ile Ağ Saldırılarının Tespit Edilmesi

BMT426 Görüntü İşleme dersi, Proje 1a (2026-2027 Güz)
Hazırlayanlar: Nisa Nur Yondemir, Işıl Cemre Sağlam

Ağ trafiği kayıtları 32 akışlık pencerelere ayrılır. Her pencereden 32×32 boyutunda üç görüntü temsili üretilir: RGB, Gramian Angular Field (GAF) ve Recurrence Plot (RP). Üçünde de aynı 26 özellik kullanılır. Görüntülerden CNN ile çıkarılan özellikler üç yolla birleştirilir (uç uca ekleme, eşit ağırlık, adaptif füzyon) ve sonuçlar Random Forest ile XGBoost'a karşı ölçülür.

## Dosyalar

| Dosya | İçerik |
|---|---|
| `Proje1a_Kod_23181616026_23181616040.ipynb` | Bütün adımların kodu ve Kaggle çalıştırmasının çıktıları (tablolar, şekiller) |
| `Proje1a_Pencere_Listesi_23181616026_23181616040.csv` | 80.964 pencerenin kimliği, kümesi (eğitim / doğrulama / test), etiketi, sınıfı ve zaman aralığı. Sütunlar noktalı virgülle ayrılmıştır. |

## Veri

CICIDS2017, zaman damgası içeren **GeneratedLabelledFlows** sürümü.

- Resmi sayfa: https://www.unb.ca/cic/datasets/ids-2017.html
- Kullanılan kopya: https://huggingface.co/datasets/bencorn/CICIDS2017 (`GeneratedLabelledFlows.zip`)

`MachineLearningCSV` sürümünde zaman damgası olmadığı için bu kodla kullanılamaz. Veri bu depoda yer almaz.

## Çalıştırma

1. Defteri Kaggle'a yükleyin ve veriyi *Add Input* ile ekleyin.
2. *Settings > Accelerator* bölümünden GPU T4 seçin.
3. Kısa bir deneme için ilk kod hücresinde `HIZLI_DENEME = True` yapın. Bu denemenin skorları sonuç olarak kullanılamaz.
4. Tam çalıştırma için `HIZLI_DENEME = False` ile *Save Version > Save & Run All* seçin. Yaklaşık 4 saat sürer.

Çalıştırılan defter: https://www.kaggle.com/code/nisnurr/notebooka658b20e3e

## Sonuçlar

Test kümesinde Macro F1, üç tohumun ortalaması ± standart sapma:

| Yöntem | İkili | 7 sınıflı |
|---|---|---|
| Random Forest | 0,9969 ± 0,0002 | 0,8172 ± 0,0002 |
| XGBoost | 0,9971 ± 0,0000 | 0,8308 ± 0,0000 |
| RGB + CNN | 0,9966 ± 0,0012 | 0,8293 ± 0,0312 |
| GAF + CNN | 0,9945 ± 0,0017 | 0,7948 ± 0,0163 |
| RP + CNN | 0,9773 ± 0,0011 | 0,7773 ± 0,0022 |
| Concatenation Fusion | 0,9965 ± 0,0006 | 0,8236 ± 0,0161 |
| Equal Weight Fusion | 0,9958 ± 0,0012 | 0,7977 ± 0,0134 |
| Adaptive Fusion | 0,9965 ± 0,0004 | 0,7997 ± 0,0113 |

- Hiçbir füzyon yöntemi tek başına RGB'yi geçememiştir.
- İkili görevde RGB, füzyon yöntemleri, Random Forest ve XGBoost ayırt edilemeyecek kadar yakındır.
- Çok sınıflı görevde adaptif füzyon, RGB'den ve diğer füzyon yöntemlerinden daha çok pencereyi yanlış sınıflandırmıştır.
- GAF ve RP'yi tek özellik yerine 26 özellikten üretmek bu iki temsili belirgin biçimde iyileştirmiş, füzyonu iyileştirmemiştir.
- Adaptif füzyonun ağırlıkları tohumdan tohuma değişmiştir; saldırı türlerini açıklamak için kullanılamaz.

## Sınırlılıklar

- Aynı saldırgan IP'si eğitimde de testte de vardır. Sonuçlar yeni bir saldırganı veya yeni bir saldırı türünü tanıma başarısı değildir.
- DoS ve DDoS'un tamamında, PortScan'in büyük bölümünde test pencereleri eğitimle aynı zaman aralıklarından gelir.
- Testte yalnızca 7 Botnet ve 10 Web Attack penceresi vardır.
- Aynı kod ve tohumlar GPU'da birebir aynı sonucu vermez; küçük farklar kesin kabul edilmemelidir.
