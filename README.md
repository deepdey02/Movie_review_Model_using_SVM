Movie Review Sentiment Classification 

This project builds a complete end-to-end sentiment analysis model using Natural Language Processing (NLP) techniques. The goal is to classify movie reviews as positive or negative based on their text content.

 Project Workflow

Data Loading & Cleaning

Loaded dataset: Movie_Review.csv

Removed missing values

Exploratory Data Analysis (EDA)

Generated WordClouds for positive and negative reviews to visualize frequently used words.

Feature Engineering

Applied TF-IDF Vectorization with max_features=2500

Converted sentiments into numerical labels (pos = 1, neg = 0)

Model Building

Used Support Vector Machine (SVM) with a linear kernel

Split dataset into training & test sets (80/20)

Model Evaluation

Accuracy score

Classification Report

Confusion Matrix visualization

 Key Libraries Used

pandas – Data handling

matplotlib – Visualizations

nltk – Text preprocessing & stopwords

wordcloud – Generating WordCloud images

scikit-learn – Vectorization, model building, evaluation

 Results

The SVM classifier achieved strong performance, correctly differentiating positive and negative movie reviews based on text content.
