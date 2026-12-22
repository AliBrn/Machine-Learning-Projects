# Car Price Prediction

## Proje Hakkında

İkinci el araçların özelliklerinden satış fiyatını tahmin eden bir regresyon projesidir. Tekrar eden kayıtlar silindikten sonra 6926 araç kaydı kullanılmıştır.

## Neler Yaptık

- Birebir aynı olan 1202 kaydı sildik.
- `23.4 kmpl`, `1248 CC`, `74 bhp` gibi metin değerleri sayıya dönüştürdük.
- Eksik ve hatalı değerleri ortalama ve interpolasyon ile doldurduk.
- Yakıt, satıcı ve araç sahibi bilgilerini One-Hot Encoding ile dönüştürdük.
- Linear Regression, Lasso Regression ve Random Forest modellerini eğitip karşılaştırdık.

## Sonuç

| Model | Test R² | Ortalama Hata | Eksi Fiyat Tahmini |
|---|---|---|---|
| Linear Regression | 0.66 | 165.406 | 85 |
| Lasso Regression | 0.66 | 165.406 | 85 |
| **Random Forest** | **0.91** | **77.399** | **0** |

Fiyatlar Hindistan rupisi cinsindendir. Doğrusal modeller pahalı araçları olduğundan ucuz, bazı ucuz araçları eksi fiyatla tahmin etti. Random Forest bu sorunu çözdü ve ortalama hatayı yarıdan fazla azalttı. 5 katlı çapraz doğrulamada ortalama R² 0.89 oldu.

## Veri Seti

**Vehicle dataset** (Nehal Birla ve ark., `Car details v3.csv`) — [Kaggle](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho)

Veri seti `Car.csv` adıyla bu klasörde yer almaktadır, ayrıca indirmeniz gerekmez. Lisans: [Open Database, Database Contents](http://opendatacommons.org/licenses/dbcl/1.0/)

## Kurulum

`pip install -r requirements.txt`
