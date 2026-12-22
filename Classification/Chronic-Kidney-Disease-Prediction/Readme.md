# Chronic Kidney Disease Prediction

## Proje Hakkında

Laboratuvar ve sağlık verilerinden kronik böbrek hastalığını tahmin eden bir sınıflandırma projesidir.

## Neler Yaptık

- Hatalı yazımları düzelttik, eksik verileri rastgele örnekleme ve mod ile doldurduk.
- Kategorik verileri Label Encoding ile dönüştürdük.
- Decision Tree modelini eğittik ve özelliklerin önemini inceledik.

## Sonuç

Model yaklaşık %97 doğruluğa ulaştı. En önemli özellik `serum_creatinine` oldu. Eksik veriler rastgele doldurulduğu için sonuç her çalıştırmada biraz değişebilir.

## Veri Seti

**Chronic Kidney Disease** (Rubini, Soundarapandian, Eswaran) — [Kaggle](https://www.kaggle.com/datasets/mansoordaku/ckdisease) · [UCI](https://archive.ics.uci.edu/dataset/336)

CSV dosyası repoya eklenmemiştir. İndirip `kidney_disease.csv` adıyla defterle aynı klasöre koyun.

## Kurulum

`pip install -r requirements.txt`
