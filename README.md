#Product Review Sentiment Analysis

This project focuses on analyzing customer product reviews and classifying them as Positive or Negative using Natural Language Processing (NLP).
The sentiment predictions are further aggregated to generate an overall product rating, providing meaningful insights at the product level.

##Objective

-Classifies product reviews as Positive or Negative
-Text feature extraction using TF-IDF
-Sentiment prediction using Logistic Regression
-Generates product-level ratings by aggregating review sentiment
-Notebook-based implementation for easy understanding

##Dataset

-The dataset consists of Amazon product reviews with attributes such as:
-review_text
-rating
-product_id
-product_name
-Other product-related metadata

Only the required columns were selected to keep the analysis focused and efficient.

##Technologies Used

-Python
-Pandas & NumPy
-Scikit-learn
-Google Colab
-TF-IDF Vectorization
-Logistic Regression

##Project Structure

-Data preprocessing – cleaning and preparing review text
-Feature extraction – TF-IDF vectorization
-Model training – Logistic Regression
-Model evaluation – accuracy, confusion matrix, classification report
-Product rating logic – sentiment aggregation per product

##Applications

-Product ranking in e-commerce platforms
-Customer feedback analysis
-Recommendation systems
-Quality assessment of products

##Future Improvements

-Add neutral sentiment classification
-Use advanced NLP models (Word Embeddings / Transformers)
-Deploy as a web application
-Combine sentiment-based ratings with real user ratings


