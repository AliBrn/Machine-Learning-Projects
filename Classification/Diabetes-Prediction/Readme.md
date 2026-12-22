# Diabetes Prediction

## Proje Hakkında

Hastaların sağlık verilerinden diyabet olup olmadığını tahmin eden bir sınıflandırma projesidir. 768 kayıt kullanılmıştır.

## Neler Yaptık

- Verileri inceledik ve aykırı değerleri IQR yöntemiyle temizledik (639 kayıt kaldı).
- Sayısal verileri StandardScaler ile standartlaştırdık.
- 8 farklı modeli 10 katlı çapraz doğrulama ile karşılaştırdık.
- Decision Tree modelini GridSearchCV ile iyileştirdik.

## Sonuç

Çapraz doğrulamada en başarılı model yaklaşık %78 doğrulukla Logistic Regression oldu. İyileştirilen Decision Tree, test verisinde %76 doğruluğa ulaştı ancak diyabetli hastaların yalnızca %37'sini yakalayabildi.

## Veri Seti

**Pima Indians Diabetes Database** (National Institute of Diabetes and Digestive and Kidney Diseases) — [Kaggle](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database)

Veri seti `diabetes.csv` adıyla bu klasörde yer almaktadır. Defteri çalıştırmadan önce `pd.read_csv(...)` satırındaki dosya yolunu `diabetes.csv` olarak değiştirin.

## Kurulum

`pip install -r requirements.txt`
