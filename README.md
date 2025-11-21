# 🎯 Sentiment Analysis Project (IMDB Dataset)

This project performs *sentiment analysis* on IMDB movie reviews using *Machine Learning*.  
It classifies each review as *Positive 👍* or *Negative 👎* using a Logistic Regression model.

This notebook is built in *Google Colab* so it can be run easily without any local setup.

---

## 📌 Features
- Loads IMDB movie reviews dataset automatically  
- Cleans and preprocesses text  
- Converts text into numerical features using *TF-IDF Vectorizer*  
- Trains a *Logistic Regression* classifier  
- Displays accuracy, classification report, and confusion matrix  
- Allows the user to input custom text and get sentiment prediction  

---

## 🧠 Machine Learning Techniques Used
- Text Cleaning (regex, lowercasing, removing symbols)
- TF-IDF Vectorization
- Logistic Regression Model
- Train/Test Split
- Confusion Matrix & Classification Report

---

## 🔧 Technologies / Libraries
- Python  
- Scikit-learn  
- Pandas, NumPy  
- Matplotlib  
- Seaborn  
- Regular Expressions (re)

---

## 🚀 How to Run the Project (Google Colab)
1. Open Google Colab  
2. Upload the notebook (.ipynb file)  
3. Run all cells in order  
4. Enter your movie review in the input box  
5. The model will predict:  
   - *Positive 👍*  
   - *Negative 👎*

---

## 📊 Model Performance
The following metrics are displayed:
- Accuracy score  
- Precision, Recall, F1-Score  
- Confusion Matrix heatmap  

---

## 📝 Custom Prediction
You can type any review like:

> "The movie was amazing and emotional!"  
Output: *Positive 👍*

> "It was boring and too long."  
Output: **Negative 👎`

---

## 📁 Dataset
IMDB Large Movie Review Dataset  
Automatically downloaded from Stanford AI website inside the notebook.

---

