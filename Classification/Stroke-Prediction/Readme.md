# Stroke Prediction

## Proje Hakkında

Hastaların sağlık ve yaşam tarzı verilerinden inme (felç) riskini tahmin eden bir sınıflandırma projesidir.

## Neler Yaptık

- Eksik BMI değerlerini Decision Tree Regressor ile doldurduk.
- Kategorik verileri sayısal değerlere dönüştürdük.
- Dengesiz sınıfları Random Under Sampling ile dengeledik.
- Logistic Regression ve Decision Tree modellerini karşılaştırdık.

## Sonuç

Logistic Regression %94 doğruluğa ulaştı ancak hiçbir inme vakasını yakalayamadı. Dengelenmiş veriyle eğitilen Decision Tree, %73 doğrulukla inme vakalarının %78'ini yakaladı.

## Veri Seti

**Stroke Prediction Dataset** (fedesoriano) — [Kaggle](https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset)

CSV dosyası repoya eklenmemiştir. İndirip `healthcare-dataset-stroke-data.csv` adıyla defterle aynı klasöre koyun.

## Kurulum

`pip install -r requirements.txt`
