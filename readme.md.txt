# Embedding-Based Tweet Sentiment Classification

 📌 Overview
This project builds an end-to-end NLP pipeline to classify tweets into **positive, negative, or neutral** sentiments using semantic embeddings. It demonstrates how modern embedding techniques improve sentiment analysis by capturing contextual meaning.

 🎯 Features
- Text preprocessing and cleaning  
- Sentence Transformer embeddings (`all-MiniLM-L6-v2`)  
- Logistic Regression classification  
- Evaluation metrics and confusion matrix  
- Exploratory Data Analysis (EDA)  
- Custom tweet predictions  

🧠 Methodology
1. Clean and preprocess tweet text  
2. Convert text into embeddings using Sentence Transformers  
3. Train a Logistic Regression model  
4. Evaluate using precision, recall, F1-score, and confusion matrix  

📊 Results
The model effectively classifies sentiments, with most confusion occurring between neutral and positive classes.

📂 Project Structure

├── Embedding_Sentiment.ipynb
├── README.md
├── requirements.txt
└── dataset.csv (optional)

▶️ Usage

Open the notebook in Jupyter Notebook or Google Colab and run all cells sequentially to reproduce the results.

🛠️ Tech Stack

Python

Scikit-learn

Sentence Transformers

Pandas & NumPy

Matplotlib & Seaborn

🚀 Future Improvements

Try advanced models like XGBoost or deep learning

Deploy as a web application

Train on larger real-time datasets

👨‍💻 Author

Sohail Choudhary