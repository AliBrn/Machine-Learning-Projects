# Customer Segmentation

## Proje Hakkında

AVM müşterilerini yıllık gelir ve harcama puanına göre benzer gruplara ayıran bir kümeleme projesidir. 200 müşteri kaydı kullanılmıştır. Veride hazır etiket yoktur, grupları model kendisi bulur (denetimsiz öğrenme).

## Neler Yaptık

- Uygun küme sayısını Elbow yöntemiyle belirledik ve Silhouette skoruyla doğruladık.
- K-Means algoritmasıyla müşterileri 5 gruba ayırdık.
- Her grubu gelir ve harcama ortalamasına göre isimlendirdik.
- Yeni bir müşterinin hangi gruba gireceğini tahmin ettik.

## Sonuç

En iyi ayrım 5 kümede elde edildi (Silhouette skoru: 0.55).

| Grup | Müşteri | Ort. yaş | Ort. gelir (bin $) | Ort. harcama puanı |
|---|---|---|---|---|
| Düşük gelir, çok harcama | 22 | 25 | 26 | 79 |
| Düşük gelir, az harcama | 23 | 45 | 26 | 21 |
| Orta gelir, orta harcama | 81 | 43 | 55 | 50 |
| Yüksek gelir, çok harcama | 39 | 33 | 87 | 82 |
| Yüksek gelir, az harcama | 35 | 41 | 88 | 17 |

En değerli grup yüksek gelirli ve çok harcayan müşterilerdir. Yüksek gelirli ama az harcayan 35 müşteri ise pazarlama için en büyük fırsattır.

## Veri Seti

**Mall Customer Segmentation Data** (Vijay Choudhary) — [Kaggle](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)

CSV dosyası repoya eklenmemiştir. İndirip `Mall_Customers.csv` adıyla defterle aynı klasöre koyun.

## Kurulum

`pip install -r requirements.txt`
