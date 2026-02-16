# Wellbeing & Nutrition Data Science Project

Bu proje, beslenme ve sağlık verilerini analiz ederek makine öğrenmesi modelleri ile tahmin ve sınıflandırma işlemleri gerçekleştiren kapsamlı bir veri bilimi projesidir.

## 📋 Proje Hakkında

Bu proje, günlük beslenme alışkanlıkları ve sağlık durumu verilerini kullanarak:
- Beslenme verilerinin detaylı analizini
- Sağlık göstergelerinin tahminini
- Farklı makine öğrenmesi modellerinin karşılaştırmalı performans analizini
- Veri görselleştirme ve istatistiksel analizleri içermektedir.

## 🛠️ Kullanılan Teknolojiler

### Veri İşleme ve Analiz
- **Pandas**: Veri manipülasyonu ve analizi
- **NumPy**: Sayısal hesaplamalar ve array işlemleri
- **SciPy**: İstatistiksel analizler

### Veri Görselleştirme
- **Matplotlib**: Temel grafik ve görselleştirme
- **Seaborn**: İstatistiksel veri görselleştirme

### Makine Öğrenmesi
- **Scikit-learn**: 
  - Regression modelleri: Linear Regression, Ridge, Lasso, Random Forest, Gradient Boosting, KNN, SVR
  - Classification modelleri: Decision Tree, KNN, Naive Bayes, SVM, Random Forest, Gradient Boosting
  - Model değerlendirme metrikleri ve cross-validation
  - Veri ön işleme: StandardScaler, SimpleImputer
  - Pipeline yapıları

- **XGBoost**: Gradient boosting framework
- **LightGBM**: Hızlı ve verimli gradient boosting

### Ortam
- **Google Colab**: Bulut tabanlı Jupyter notebook ortamı

## 📊 Veri Setleri

Proje aşağıdaki veri setlerini kullanmaktadır:
- **Nutrition Dataset**: Günlük beslenme verileri (kalori, protein, karbonhidrat, yağ, lif, şeker, sodyum, kolesterol vb.)
- **Wellbeing Dataset**: Sağlık ve refah göstergeleri
- **Meals Dataset**: 5000 kullanıcının 14 günlük yemek verileri
- **Wellbeing Dataset**: 5000 kullanıcının 14 günlük sağlık durumu verileri

## 🎯 Proje Özellikleri

### 1. Veri Ön İşleme
- Eksik veri analizi ve doldurma
- Veri temizleme ve dönüştürme
- Özellik mühendisliği
- Veri normalizasyonu ve standardizasyonu

### 2. Keşifsel Veri Analizi (EDA)
- Veri setlerinin istatistiksel özetleri
- Korelasyon analizleri
- Dağılım ve trend analizleri
- Görselleştirmeler ile veri keşfi

### 3. Makine Öğrenmesi Modelleri

#### Regression Modelleri
- Linear Regression
- Ridge Regression
- Lasso Regression
- Random Forest Regressor
- Gradient Boosting Regressor
- K-Nearest Neighbors Regressor
- Support Vector Regressor (SVR)
- XGBoost Regressor
- LightGBM Regressor

#### Classification Modelleri
- Decision Tree Classifier
- K-Nearest Neighbors Classifier
- Gaussian Naive Bayes
- Support Vector Classifier (SVC)
- Random Forest Classifier
- Gradient Boosting Classifier
- XGBoost Classifier
- LightGBM Classifier

### 4. Model Değerlendirme
- Cross-validation ile model performans değerlendirmesi
- GridSearchCV ile hiperparametre optimizasyonu
- Regression metrikleri: MSE, MAE, R² Score
- Classification metrikleri: Accuracy, Precision, Recall, F1-Score
- Confusion Matrix analizleri

## 📁 Proje Yapısı

```
wellbeing_nutrition_data_science_project/
│
├── wellbeing_nutrition_data_science_project.ipynb  # Ana Jupyter notebook
└── README.md                                        # Proje dokümantasyonu
```

## 🚀 Kullanım

1. Projeyi klonlayın veya indirin
2. Google Colab veya Jupyter Notebook ortamında açın
3. Gerekli kütüphanelerin yüklü olduğundan emin olun:
   ```python
   pip install pandas numpy matplotlib seaborn scikit-learn scipy xgboost lightgbm
   ```
4. Veri setlerini yükleyin (Google Drive'dan veya lokal dosyalardan)
5. Notebook'u hücre hücre çalıştırın

## 📈 Sonuçlar

Proje, farklı makine öğrenmesi modellerinin performanslarını karşılaştırarak en iyi modeli belirler ve detaylı analiz sonuçları sunar.

## 👤 Yazar

Batuhan Başlar

## 📝 Lisans

Bu proje eğitim amaçlıdır.
