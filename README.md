# data-mining-kmeans-decision-tree

Veri madenciliği tekniklerini Python ile uygulayan iki Jupyter Notebook içeren bir ödev projesi. K-Means kümeleme ve Karar Ağacı sınıflandırma algoritmalarını gerçek veri setleri üzerinde göstermektedir.

## 📁 Proje Yapısı

```
data-mining-kmeans-decision-tree/
│
├── 01_kmeans_clustering.ipynb        # K-Means kümeleme analizi
├── 02_decision_tree_classifier.ipynb # Karar Ağacı sınıflandırma
├── dataset_credit_score.xlsx         # Kredi skoru veri seti (K-Means için)
├── dataset_weather_game.xlsx         # Hava durumu/oyun veri seti (Karar Ağacı için)
├── homework_report.docx              # Ödev raporu
├── homework_03_report.docx           # Ödev 3 raporu
└── README.md
```

## 📓 Notebook İçerikleri

### 01_kmeans_clustering.ipynb
Kredi skoru veri seti üzerinde K-Means kümeleme algoritması uygulaması.

- Veri yükleme ve temizleme (eksik değer doldurma, gürültü filtreleme)
- Min-Max normalizasyon ve Z-Score standardizasyonu
- K-Means ile 3 küme oluşturma
- Sonuçların görselleştirilmesi

**Kullanılan kütüphaneler:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`

### 02_decision_tree_classifier.ipynb
Hava durumu veri seti üzerinde Karar Ağacı sınıflandırma algoritması uygulaması.

- Kategorik değişkenlerin Label Encoding ile dönüştürülmesi
- Eğitim/test verisi ayrımı (%70 / %30)
- Entropy kriterli Karar Ağacı eğitimi
- Ağacın görselleştirilmesi

**Kullanılan kütüphaneler:** `pandas`, `scikit-learn`, `matplotlib`

## 🚀 Kurulum ve Çalıştırma

### Gereksinimler

```bash
pip install pandas numpy scikit-learn matplotlib openpyxl jupyter
```

### Çalıştırma

```bash
jupyter notebook
```

Tarayıcıda açılan arayüzden ilgili notebook dosyasını seçin.

## 🛠️ Kullanılan Teknolojiler

| Teknoloji | Versiyon |
|-----------|----------|
| Python | 3.12+ |
| pandas | - |
| numpy | - |
| scikit-learn | - |
| matplotlib | - |
| Jupyter Notebook | - |

## 📊 Veri Setleri

- **dataset_credit_score.xlsx** — Yaş, Kredi Skoru ve Şehir bilgilerini içeren müşteri veri seti. K-Means kümeleme analizinde kullanılmaktadır.
- **dataset_weather_game.xlsx** — Hava, Isı, Nem ve Rüzgar değişkenlerine göre oyun oynanıp oynanmayacağını gösteren veri seti. Karar Ağacı sınıflandırmasında kullanılmaktadır.

## 👤 Yazar

**Yunus Emre Uluç** — 220912027

---

> Bu proje bir ders ödevi kapsamında hazırlanmıştır.
