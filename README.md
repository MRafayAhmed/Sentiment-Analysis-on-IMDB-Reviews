# Sentiment-Analysis-on-IMDB-Reviews
**Project Steps**
1.Text Preprocessing
   * Each review is:
     * Lowercased
     * Tokenized into words
     * Stripped of stopwords (common non-informative words like "the", "is")
     * Lemmatized (words are reduced to their root forms, e.g., “running” → “run”)
2. Feature Engineering
* Cleaned reviews are converted into numerical form using **TF-IDF vectorization**, which reflects the importance of each word across the dataset.
3. Model Training
   * The dataset is split into **training and testing sets** (80/20 split).
   * A **Logistic Regression** model is trained to classify sentiments.
4. Model Evaluation
   * Performance is measured using:

     * **Precision**
     * **Recall**
     * **F1-score**
   * Printed in a classification report.
5. Sentiment Prediction
* You can pass any new string to the `predict_sentiment()` function and get a sentiment classification ("Positive" or "Negative").

## How to Run the Script
1. Install Required Libraries
   Make sure you have the dependencies installed. Run this in terminal:

   ```bash
   pip install pandas nltk scikit-learn
   ```
2. Download NLTK Data
   The script automatically downloads:

   * Tokenizer data (`punkt`)
   * Stopword list
   * WordNet lemmatizer
3. Check Folder Path
   Ensure the following directory exists and has `pos/` and `neg/` subfolders:

   ```
   C:/Users/Ansar-PC/.cache/kagglehub/datasets/pawankumargunjan/imdb-review/versions/3/aclImdb/train
   ```
4. Run the Script
   Run from terminal or IDE:

   ```bash
   python Sentiment.py
   ```
# Observations
* Accuracy depends heavily on:
  * Quality of data
  * Balance between positive and negative samples
  * TF-IDF feature selection (e.g., number of `max_features`)
* **Lemmatization** improves performance over basic stemming by preserving word context.
* **Improvements you could try:**

  * Use **word embeddings** (e.g., Word2Vec or GloVe)
  * Use deep learning models (e.g., LSTM, BERT)
  * Use the **test folder** for final evaluation
