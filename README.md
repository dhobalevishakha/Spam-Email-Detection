# Email Spam Detection using Machine Learning

## Overview

This project is a Machine Learning and Natural Language Processing (NLP) based application that classifies emails as **Spam** or **Ham (Not Spam)**. It preprocesses email text, extracts meaningful features, and trains a machine learning model to accurately identify spam emails.

## Features

- Email text preprocessing using NLP
- Spam and Ham email classification
- Feature extraction using CountVectorizer/TF-IDF
- Machine learning model training and prediction
- Model evaluation using Accuracy Score, Confusion Matrix, and ROC Curve
- Data visualization using graphs and WordCloud

## Tech Stack

**Programming Language:** Python

**Libraries:** Pandas, NumPy, NLTK, Scikit-learn, Matplotlib, Seaborn, Plotly, WordCloud

**Tools:** Jupyter Notebook, VS Code, Git, GitHub

## Project Structure

```text
Spam-Detection-main/
├── EmailSpamDetection.ipynb
├── spam_ham_dataset.csv
└── README.md
```

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/dhobalevishakha/Spam-Email-Detection
   ```

2. Navigate to the project directory:
   ```bash
   cd Spam-Email-Detection
   ```

3. Install the required dependencies:
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn nltk wordcloud plotly gensim
   ```

4. Download the required NLTK resources:
   ```python
   import nltk
   nltk.download('punkt')
   nltk.download('stopwords')
   ```

## How to Run

1. Open `EmailSpamDetection.ipynb` in Jupyter Notebook or VS Code.
2. Restart the kernel.
3. Run all notebook cells sequentially.
4. View the model predictions, evaluation metrics, and visualizations.

## Results

The model classifies emails as Spam or Ham and is evaluated using:

- Accuracy Score
- Confusion Matrix
- Precision
- Recall
- F1-Score
- ROC Curve

## Future Enhancements

- Develop a web interface using Streamlit or Flask.
- Improve performance using advanced deep learning models.
- Enable real-time email classification.
- Support multilingual email datasets.

## Author

**Vishakha Bhimrao Dhobale**

Final Year B.E. Student  
Artificial Intelligence and Data Science
