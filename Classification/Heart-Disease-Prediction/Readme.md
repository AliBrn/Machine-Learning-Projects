# Heart Disease Prediction

## Proje Hakkında

Bu proje, makine öğrenmesi algoritmaları kullanılarak bireylerin sağlık verileri üzerinden kalp hastalığı durumunun tahmin edilmesini amaçlamaktadır. Çok sınıflı sınıflandırma (Multiclass Classification) problemi ele alınmıştır.

## Proje Aşamaları

- Keşifsel veri analizi (EDA)
- Eksik verilerin doldurulması
- Eğitim ve test verilerinin ayrılması
- Sayısal verilerin standardizasyonu
- Kategorik verilerin One-Hot Encoding ile dönüştürülmesi
- Modellerin eğitilmesi ve performanslarının değerlendirilmesi

## Kullanılan Algoritmalar

- Random Forest Classifier
- K-Nearest Neighbors (KNN)
- Voting Classifier (Soft Voting)

Model performansı Accuracy, Confusion Matrix ve Classification Report kullanılarak değerlendirilmiştir.

## Kullanılan Kütüphaneler

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Kurulum

`pip install pandas numpy matplotlib seaborn scikit-learn`

## Veri Seti

Projede Kaggle üzerinden temin edilen Heart Disease Data veri seti kullanılmıştır.

- [Heart Disease Data – Kaggle](https://www.kaggle.com/datasets/redwankarimsony/heart-disease-data)

## Proje Dosyaları

- `Heart_Disease_Prediction.ipynb` — Veri analizi ve model geliştirme çalışmaları.
- `heart_disease.csv` — Kullanılan veri seti (Kaggle üzerinden indirilebilir).
- `Readme.md` — Proje açıklaması.

Projeyi Google Colab veya Jupyter Notebook üzerinden çalıştırabilirsiniz. Veri setinin dosya yolunu çalışma ortamınıza göre güncellemeniz gerekmektedir.

Bu proje eğitim ve makine öğrenmesi uygulamaları amacıyla geliştirilmiştir.
