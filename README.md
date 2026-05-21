# Medical Supplies Recommender System

A hybrid recommendation engine for a medical supplies company that combines popularity-based, content-based, and collaborative filtering strategies to personalize product suggestions for healthcare providers.

---

## English

### About

This project implements a hybrid recommender system designed to enhance sales and customer experience for a medical supplies company. By leveraging data science and NLP techniques, the system identifies top-selling products, predicts customer preferences, and recommends items with comparable features — helping healthcare providers find the supplies they need faster.

### Features

- **Popularity-based Filtering:** Recommends the most frequently purchased items across all customers
- **Content-based Filtering:** Uses TF-IDF vectorization and cosine similarity on product descriptions to find similar items
- **Collaborative Filtering / Matrix Factorization:** Predicts user preferences from historical purchase interactions
- Full NLP preprocessing pipeline: cleaning, tokenization, stop-word removal

### Dataset

The project uses a dataset containing:

| Table | Contents |
|---|---|
| Customers | IDs, names, company info, account details |
| Products | IDs, names, descriptions, materials, sizes, medical attributes |
| Orders | Transaction history linking customers to products |

> Data privacy is maintained; sensitive customer information should be handled according to compliance standards.

### Model Architecture / Tech Stack

**NLP Pipeline:**
1. Remove missing values from text fields
2. Normalize punctuation and newlines with regex
3. Tokenize text with NLTK
4. Remove English stop words
5. Apply TF-IDF vectorization → cosine similarity matrix

**Tech Stack:** Python · pandas · NumPy · NLTK · scikit-learn (`TfidfVectorizer`, `cosine_similarity`) · Jupyter Notebook

### Business Value

- Drives revenue through targeted cross-selling and up-selling
- Ensures clinical relevance in product suggestions
- Personalizes the experience for healthcare procurement teams

### How to Run

```bash
git clone https://github.com/MMertAvc/medical-supplies-recommender-system.git
cd medical-supplies-recommender-system
pip install -r requirements.txt
```

Download NLTK data (auto-downloaded in the notebook, or manually):
```python
import nltk
nltk.download('punkt')
nltk.download('stopwords')
```

```bash
jupyter notebook "Recommender system for a medical supplies company.ipynb"
```

### Requirements

```
pandas
numpy
nltk
scikit-learn
jupyter
```

---

## Türkçe

### Hakkında

Bu proje, bir tıbbi malzeme şirketi için satışları ve müşteri deneyimini geliştirmek amacıyla tasarlanmış hibrit bir öneri sistemi uygular. Veri bilimi ve NLP tekniklerinden yararlanarak en çok satan ürünleri belirler, müşteri tercihlerini tahmin eder ve benzer özelliklere sahip ürünler önerir; sağlık sağlayıcılarının ihtiyaç duydukları malzemeleri daha hızlı bulmalarını sağlar.

### Özellikler

- **Popülerlik Tabanlı Filtreleme:** Tüm müşteriler arasında en sık satın alınan ürünleri önerir
- **İçerik Tabanlı Filtreleme:** Benzer ürünleri bulmak için ürün açıklamalarında TF-IDF vektörleştirme ve kosinüs benzerliği kullanır
- **İşbirlikçi Filtreleme / Matris Ayrıştırma:** Geçmiş satın alma etkileşimlerinden kullanıcı tercihlerini tahmin eder
- Tam NLP ön işleme hattı: temizleme, tokenizasyon, durma kelimesi kaldırma

### Veri Seti

| Tablo | İçerik |
|---|---|
| Müşteriler | Kimlikler, isimler, şirket bilgileri, hesap detayları |
| Ürünler | Kimlikler, isimler, açıklamalar, malzemeler, boyutlar, tıbbi özellikler |
| Siparişler | Müşterileri ürünlere bağlayan işlem geçmişi |

> Veri gizliliği korunur; hassas müşteri bilgileri uyumluluk standartlarına göre işlenmelidir.

### Model Mimarisi / Teknoloji Yığını

**NLP İşlem Hattı:**
1. Metin alanlarındaki eksik değerleri kaldırma
2. Noktalama ve satır sonlarını regex ile normalleştirme
3. NLTK ile metni tokenize etme
4. İngilizce durma kelimelerini kaldırma
5. TF-IDF vektörleştirme → kosinüs benzerlik matrisi

**Teknoloji Yığını:** Python · pandas · NumPy · NLTK · scikit-learn (`TfidfVectorizer`, `cosine_similarity`) · Jupyter Notebook

### İş Değeri

- Hedefli çapraz satış ve üst satış yoluyla geliri artırır
- Ürün önerilerinde klinik uygunluğu sağlar
- Sağlık satın alma ekipleri için deneyimi kişiselleştirir

### Nasıl Çalıştırılır

```bash
git clone https://github.com/MMertAvc/medical-supplies-recommender-system.git
cd medical-supplies-recommender-system
pip install -r requirements.txt
```

NLTK verilerini indirin (not defterinde otomatik indirilir, veya manuel):
```python
import nltk
nltk.download('punkt')
nltk.download('stopwords')
```

```bash
jupyter notebook "Recommender system for a medical supplies company.ipynb"
```

### Gereksinimler

```
pandas
numpy
nltk
scikit-learn
jupyter
```
