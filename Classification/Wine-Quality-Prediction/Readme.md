# Wine Quality Prediction

## Proje Hakkında

Kırmızı şarabın kimyasal özelliklerinden kalitesinin iyi olup olmadığını tahmin eden bir sınıflandırma projesidir. 1599 kayıt kullanılmıştır.

## Neler Yaptık

- Verileri grafikler ve korelasyon matrisiyle inceledik.
- Kalite puanı 7 ve üzeri olan şarapları "iyi", diğerlerini "kötü" olarak etiketledik.
- Random Forest modelini eğittik.
- Modeli yeni bir şarap örneğiyle denedik.

## Sonuç

Model test verisinde yaklaşık %87 doğruluğa ulaştı. Veri dengesizdir: test verisinin %85'i zaten "kötü" sınıfındadır. Bu nedenle doğruluk tek başına yeterli bir ölçüt değildir. Sonuç her çalıştırmada biraz değişebilir.

## Veri Seti

**Red Wine Quality** (Cortez ve ark., 2009) — [Kaggle](https://www.kaggle.com/datasets/uciml/red-wine-quality-cortez-et-al-2009) · [UCI](https://archive.ics.uci.edu/dataset/186/wine+quality)

CSV dosyası repoya eklenmemiştir. İndirip `winequality-red.csv` adıyla defterle aynı klasöre koyun. UCI sürümünde sütunlar noktalı virgülle ayrıldığı için Kaggle sürümünü kullanın.

## Kurulum

`pip install -r requirements.txt`
