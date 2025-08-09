# How It Works

## 1. Data Loading
- Load `IMDB Dataset.csv` into a Pandas DataFrame.
- Check for null values, data balance, and review length statistics.

## 2. Preprocessing
- Convert text to lowercase.
- Remove HTML tags, punctuation, and special characters.
- Remove stopwords using NLTK.
- Tokenize and clean text.

## 3. Feature Extraction
- Apply **TF-IDF Vectorization** with:
  - `max_features=5000`
  - `ngram_range=(1,2)`
  - `min_df=5`, `max_df=0.9`

## 4. Model Training
- Train and compare:
  - Logistic Regression
  - Multinomial Naive Bayes
  - Linear SVM
  - Random Forest

## 5. Evaluation
- Metrics: Accuracy, Confusion Matrix, Classification Report.
- Select best-performing model.

## 6. Prediction
- Use `predict_sentiment()` to classify new text as Positive or Negative.

## 7. Saving Model
- Save with `joblib.dump(model, "sentiment_model.pkl")`.
