# Spam Mail Prediction

## Proje Hakkında

Mesajların spam olup olmadığını tahmin eden bir metin sınıflandırma projesidir. 5572 mesaj kullanılmıştır.

## Neler Yaptık

- Etiketleri sayısal değerlere dönüştürdük (spam: 1, ham: 0).
- Mesajları TF-IDF yöntemiyle sayısal hale getirdik.
- Logistic Regression modelini eğittik.
- Modeli yeni bir mesajla denedik.

## Sonuç

Model test verisinde yaklaşık %97 doğruluğa ulaştı. Eğitim ve test sonuçları birbirine çok yakındır.

## Veri Seti

**SMS Spam Collection** (Almeida, Hidalgo) — [UCI](https://archive.ics.uci.edu/dataset/228/sms+spam+collection)

Veri seti `mail_data.csv` adıyla bu klasörde yer almaktadır, ayrıca indirmeniz gerekmez. Lisans: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Kurulum

`pip install -r requirements.txt`
