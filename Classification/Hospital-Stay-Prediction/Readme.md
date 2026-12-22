# Hospital Stay Prediction

## Proje Hakkında

Hastaların hastanede kaç gün yatacağını tahmin eden bir projedir. Yaklaşık 2,1 milyon kayıt kullanılmıştır.

## Neler Yaptık

- Gereksiz sütunları ve eksik verileri temizledik.
- Kategorik verileri sayısal değerlere dönüştürdük.
- Yatış süresini önce gün olarak (regresyon), sonra gün aralığı olarak (sınıflandırma) Decision Tree ile tahmin ettik.

## Sonuç

Regresyonda test RMSE 6,24 gün, sınıflandırmada test doğruluğu %74 oldu. Model kısa yatışlarda başarılı, uzun yatışlarda zayıftır.

## Veri Seti

****Hospital Inpatient Discharges (SPARCS De-Identified): 2021** (New York Eyaleti Sağlık Bakanlığı) — [Kaggle](https://www.kaggle.com/datasets/bhautikmangukiya12/hospital-inpatient-discharges-dataset) · [Health Data NY](https://health.data.ny.gov)

CSV dosyası repoya eklenmemiştir. İndirip `Hospital_Inpatient_Discharges.csv` adıyla defterle aynı klasöre koyun.

## Kurulum

`pip install -r requirements.txt`
