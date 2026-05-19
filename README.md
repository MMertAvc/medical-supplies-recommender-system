# Medical Supplies Recommender System

## Project Overview
This project implements a hybrid recommender system designed to enhance sales and customer experience for a medical supplies company. By leveraging data science and machine learning techniques, the system aims to identify top-selling products, predict customer preferences, and recommend items with comparable features.

The approach combines multiple recommendation strategies:
- **Popularity-based Filtering:** Identifying and recommending the most frequently purchased items.
- **Content-based Filtering:** Utilizing Natural Language Processing (NLP) to analyze product descriptions and recommend similar items using cosine similarity and TF-IDF vectorization.
- **Collaborative Filtering / Matrix Factorization:** Predicting user preferences based on historical interaction data.

## Business Value
By addressing procurement complexities and improving decision-making, this system is designed to:
- Drive revenue growth through targeted cross-selling and up-selling.
- Ensure clinical relevance and compliance in product suggestions.
- Personalize the user experience, making it easier for healthcare providers to find the supplies they need.

## Dataset
The project utilizes a dataset containing detailed information about:
- **Customers:** IDs, names, company information, and account details.
- **Products:** IDs, names, short and long descriptions, materials, sizes, and specific medical attributes.
- **Orders:** Transaction history linking customers to specific products and order totals.

*(Note: Data privacy is maintained, and sensitive customer information should be treated according to compliance standards).*

## Technologies & Libraries Used
- **Python 3.x**
- **Pandas & NumPy:** For data manipulation, cleaning, and analysis.
- **NLTK (Natural Language Toolkit):** For text preprocessing, tokenization, and stop-word removal.
- **Scikit-Learn:** For implementing machine learning models, specifically `TfidfVectorizer` for feature extraction from text.
- **Jupyter Notebook:** For interactive data exploration and model development.

## Data Preprocessing Pipeline
1. **Data Cleaning:** Handling missing values, especially in critical text fields like product descriptions.
2. **Text Normalization:** Removing punctuation and newline characters using Regular Expressions (`re`).
3. **NLP Processing:** 
   - Tokenizing text data.
   - Removing English stop words to focus on meaningful terms.
4. **Feature Engineering:** Applying TF-IDF (Term Frequency-Inverse Document Frequency) to convert textual product descriptions into numerical sparse matrices, preparing them for similarity calculations.

## Installation and Setup

1. **Clone the repository:**
   ```bash
   git clone <your-repository-url>
   cd "9 - Recommender system for a medical supplies company"
   ```

2. **Create a virtual environment (Optional but recommended):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use: venv\Scripts\activate
   ```

3. **Install the dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Download NLTK Data:**
   The script requires specific NLTK datasets. They are automatically downloaded in the notebook, but you can also run:
   ```python
   import nltk
   nltk.download('punkt')
   nltk.download('stopwords')
   ```

5. **Run the Jupyter Notebook:**
   ```bash
   jupyter notebook "Recommender system for a medical supplies company.ipynb"
   ```

## Future Enhancements
- Fine-tuning the Matrix Factorization model.
- Implementing a real-time API for serving recommendations.
- A/B testing recommendation strategies to measure actual conversion lift.
