# 🎬 Movie Recommender System

A **content-based Movie Recommendation System** built using Machine Learning and deployed with Streamlit.
It suggests similar movies based on user input and displays movie posters using the TMDB API.

---

## 🚀 Features

* 🔍 Search movies with smart dropdown suggestions
* 🎯 Get top similar movie recommendations
* 🖼️ Displays movie posters using TMDB API
* ⚡ Fast recommendations using precomputed similarity matrix
* 🎨 Interactive and user-friendly UI with Streamlit

---

## 🧠 How It Works

* Converts movie metadata into numerical vectors using **TF-IDF / CountVectorizer**
* Computes similarity using **cosine similarity**
* Recommends movies based on similarity scores

---

## 🛠️ Tech Stack

* Python
* Pandas, NumPy
* Scikit-learn
* Streamlit
* TMDB API

---

## 📂 Project Structure

```
movie-rec/
│── app.py
│── model/
│   ├── movie_list.pkl
│   ├── similarity.pkl
│── screenshots/
│   ├── home.png
│   ├── recommendations.png
│── requirements.txt
│── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```bash
git clone https://github.com/shaaaliniii/movie-recommender-system.git
cd movie-rec
```

---

### 2️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

---

### 3️⃣ Add TMDB API Key

* Go to: https://www.themoviedb.org/settings/api
* Generate your API key
* Replace it in `app.py`:

```python
api_key = "YOUR_API_KEY"
```

---

### 4️⃣ Run the app

```bash
streamlit run app.py
```

---

## 📸 Screenshots

### 🔍 Home Page
<img width="1910" height="1016" alt="image" src="https://github.com/user-attachments/assets/a7ca0b86-29cd-42ab-b103-7403f1339d90" />
<img width="1887" height="893" alt="image" src="https://github.com/user-attachments/assets/62dad06f-a6b9-488d-bc0c-569dd7cb89e5" />
<img width="1454" height="773" alt="image" src="https://github.com/user-attachments/assets/a5b1bf58-30f8-4188-8ea3-8252c9fb8966" />
<img width="1834" height="889" alt="image" src="https://github.com/user-attachments/assets/1111c223-1340-498f-9972-22c08052688f" />
<img width="382" height="649" alt="image" src="https://github.com/user-attachments/assets/d8bf29a4-01d5-4163-8695-324d36a45002" />
<img width="394" height="319" alt="image" src="https://github.com/user-attachments/assets/a333a985-33a1-47bb-aa7d-b8c06e3cfabd" />


---

## 🌐 Future Improvements

* 🎥 Add trailer preview
* ⭐ Add user ratings
* 🌍 Deploy online (Streamlit Cloud / Render)
* 🤖 Hybrid recommendation system

---

## 🙌 Acknowledgements

* TMDB API for movie data
* Scikit-learn for machine learning tools

---

## 📌 Author

**Shalini Singh**
GitHub: https://github.com/shaaaliniii

---

⭐ If you like this project, consider giving it a star!
