# Sonar Rock vs Mine Prediction

## Proje Hakkında

Sonar sinyallerinden bir cismin kaya mı mayın mı olduğunu tahmin eden bir sınıflandırma projesidir. 60 özellikli 208 kayıt kullanılmıştır.

## Neler Yaptık

- Sınıf dağılımını ve sınıf ortalamalarını inceledik.
- Veriyi sınıf oranlarını koruyarak eğitim ve test olarak ayırdık.
- Logistic Regression modelini eğittik.
- Modeli yeni bir sinyal örneğiyle denedik.

## Sonuç

Model eğitim verisinde %83, test verisinde %76 doğruluğa ulaştı. Test seti yalnızca 21 kayıttan oluştuğu için sonuç yaklaşık bir değer olarak görülmelidir.

## Veri Seti

**Connectionist Bench (Sonar, Mines vs. Rocks)** (Sejnowski, Gorman) — [UCI](https://archive.ics.uci.edu/dataset/151/connectionist+bench+sonar+mines+vs+rocks)

Veri seti `Sonar.csv` adıyla bu klasörde yer almaktadır, ayrıca indirmeniz gerekmez. Lisans: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Kurulum

`pip install -r requirements.txt`
