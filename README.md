# Makine Öğrenmesi Dönem Projesi: Telco Müşteri Kaybı (Churn) Tahmini

**Ders:** Makine Öğrenmesi, 2026–2027 Güz
**Öğrenci:** (Mehmet Zahid Aksay, 300125027)
**Çalışma biçimi:** Bireysel

## Problem
Bir telekom müşterisinin son ay içinde şirketten ayrılıp ayrılmadığını (`Churn`: Yes/No) tahmin eden iki sınıflı bir sınıflandırma problemi. KNN, SVM (RBF) ve Decision Tree modelleri karşılaştırılmıştır. Ana ölçüt Macro F1'dir.

## Veri seti
- **Ad:** Telco Customer Churn (IBM Sample Data Sets), 7.043 satır, 21 sütun
- **Kaggle:** https://www.kaggle.com/datasets/blastchar/telco-customer-churn
- **IBM orijinal kaynak:** https://community.ibm.com/community/user/blogs/steven-macko/2019/07/11/telco-customer-churn-1113
- **Lisans:** (Kaggle sayfasındaki lisansı buraya yaz)
- **Dosya:** `WA_Fn-UseC_-Telco-Customer-Churn.csv` (pakete dahildir)
- **Hedef sütun:** `Churn`. `customerID` sütunu modelden çıkarılmıştır.

## Dosyalar
| Dosya | Açıklama |
|---|---|
| `ML_TermProject.ipynb` | Tüm kod, grafikler, tablolar ve yorumlar |
| `WA_Fn-UseC_-Telco-Customer-Churn.csv` | Veri dosyası |
| `requirements.txt` | Gerekli Python paketleri |
| `README.md` | Bu dosya |
| `Rapor.pdf` | Kısa rapor (varsa) |

## Çalıştırma adımları
1. Python 3 kurulu olmalıdır.
2. Paketleri kur: `pip install -r requirements.txt`
3. CSV dosyasını notebook ile aynı klasörde tut.
4. `jupyter notebook` komutuyla `ML_TermProject.ipynb` dosyasını aç.
5. **Kernel → Restart & Run All** ile tüm hücreleri sırayla çalıştır (birkaç dakika sürer).

Colab kullanılacaksa CSV dosyasını sol taraftaki dosya simgesinden yükleyip **Runtime → Run all** yeterlidir.

Tüm rastgelelik `random_state=42` ile sabitlenmiştir, sonuçlar tekrar üretilebilir.

## Python ve kütüphaneler
Python 3, numpy, pandas, matplotlib, seaborn, scikit-learn (>=1.2), scipy, statsmodels.

## Yöntem özeti
1. EDA: boyut, sınıf dağılımı, eksik değerler, tekrar eden satırlar, grafikler
2. %70 / %15 / %15 stratified Train / Validation / Test ayrımı
3. Pipeline ile ön işleme: sayısal sütunlarda medyan doldurma ve StandardScaler, kategorik sütunlarda OneHotEncoder
4. Üç baseline model, validation üzerinde Macro F1 ile hiperparametre seçimi
5. Yalnızca Train üzerinde 5-fold stratified cross-validation
6. Train + Validation ile son eğitim, Test üzerinde tek seferlik değerlendirme
7. Validation'a göre seçilen en iyi iki model için exact McNemar testi

## İş bölümü
| Bölüm | Sorumlu |
|---|---|
| Veri seti seçimi, EDA, ön işleme | (ad soyad) |
| Modelleme, hiperparametre seçimi, CV | (ad soyad) |
| Test değerlendirmesi, McNemar testi | (ad soyad) |
| Yorumlar, rapor, README | (ad soyad) |

Proje bireysel yürütülmüştür; tüm bölümlerin sorumlusu aynı kişidir.
