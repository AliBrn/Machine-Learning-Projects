# Fake News Prediction

## Proje Hakkında

Haberlerin gerçek mi sahte mi olduğunu tahmin eden bir metin sınıflandırma projesidir. 20.800 İngilizce haber kullanılmıştır.

## Neler Yaptık

- Boş değerleri doldurduk, yazar ve başlık bilgilerini birleştirdik.
- Metinleri temizledik, gereksiz kelimeleri (stopwords) çıkardık ve kelimeleri köklerine indirdik (stemming).
- Metinleri TF-IDF yöntemiyle sayısal hale getirdik.
- Logistic Regression modelini eğittik.

## Sonuç

Model test verisinde yaklaşık %98 doğruluğa ulaştı. Haberin tam metni değil, yalnızca yazar ve başlık bilgisi kullanıldığı için model farklı kaynaklardan gelen haberlerde aynı başarıyı göstermeyebilir.

## Veri Seti

**Fake News** — [Kaggle](https://www.kaggle.com/datasets/marwanelmahalawy/fake-news)

CSV dosyası büyük olduğu için (yaklaşık 98 MB) repoya eklenmemiştir. Kaggle sayfasından `train.csv` dosyasını indirip defterle aynı klasöre koyun.

## Kurulum

`pip install -r requirements.txt`
