
# 📰 Fake News Detection using Machine Learning

This is a complete end-to-end Machine Learning project that detects whether a given news article is **Fake** or **Real**, using Natural Language Processing (NLP) techniques and TF-IDF vectorization.

It uses a Logistic Regression model trained on real-world news data, and includes a live demo using Gradio.

---

## 📁 Project Structure

```
Fake-News-Detection/
├── fake_news_detector.ipynb       # Jupyter Notebook (Google Colab)
├── app_gradio.py                  # Python script for Gradio app (optional)
├── news_model.pkl                 # Saved trained ML model
├── tfidf_vectorizer.pkl           # Saved TF-IDF vectorizer
├── requirements.txt               # Required libraries
└── README.md                      # Project overview (you are here)
```

---

## 🚀 Features

✅ Real-time fake news detection  
✅ Cleaned and preprocessed real-world dataset  
✅ TF-IDF text vectorization  
✅ Trained Logistic Regression model  
✅ Accuracy: **98.7%** on test data  
✅ Gradio-powered interactive app to test any news input

---

## 📦 Dataset Used

- [Fake and Real News Dataset – Kaggle](https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset)  
- Contains two CSV files: `Fake.csv` and `True.csv`

---

## 🧠 Model Info

- **Model**: Logistic Regression  
- **Vectorizer**: TF-IDF (max_features=5000)  
- **Evaluation**:
  - Accuracy: **98.7%**
  - F1 Score: 0.99
  - Low false positives/negatives

---

## 🛠 How to Run Locally

### 🔹 1. Clone this Repository

```bash
git clone https://github.com/your-username/Fake-News-Detection.git
cd Fake-News-Detection
```

### 🔹 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 🔹 3. Run the Gradio App

```bash
python app_gradio.py
```

Gradio will open a browser window where you can test your model live by entering a news headline or article text.

---

## 💡 Sample Inputs to Try

**Real News**:
- "India successfully lands Chandrayaan-3 on the Moon."
- "Apple launches iPhone with advanced AI camera features."

**Fake News**:
- "NASA admits the moon landing was faked in a studio."
- "Drinking bleach daily cures all diseases, experts say."

---

## 📸 Screenshots (Optional)

_Add screenshots of your model interface or Colab notebook here to visually showcase your project._

---

## 📌 Dependencies

```txt
pandas
numpy
scikit-learn
nltk
gradio
```

---

## 👩‍💻 Built By

**Abhigna Rao Lingala**  
B.Tech CSE student | ML & AI enthusiast  
🔗 [LinkedIn Profile](https://www.linkedin.com/in/your-link)  
📧 [your.email@example.com](mailto:your.email@example.com)

---

## 🌟 Acknowledgements

- [Kaggle dataset](https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset)
- Gradio team for their awesome UI library

---

## 📣 License

This project is licensed under the [MIT License](https://choosealicense.com/licenses/mit/).
