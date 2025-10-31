![Netflix ML Project Banner](netflix_yashvi_banner.jpg)


# 🎬 Netflix ML — Movie vs TV Show Classifier  

Ever wondered how Netflix decides what’s a **Movie** and what’s a **TV Show** based on its metadata? 🤔  
In this project, I built a **Machine Learning model** that classifies Netflix titles using real-world data, visual exploration, and smart feature engineering! 🚀  

---

## 🎯 Objective  
The goal of this project is to analyze Netflix’s catalog and build a predictive model that can classify a title as either a **Movie 🎥** or a **TV Show 📺** based on its attributes — duration, genre, rating, release year, and more.  

---

## 🧠 Project Workflow  

🔹 **1. Data Collection:**  
Dataset — *Netflix Movies and TV Shows Clustering.csv*  

🔹 **2. Data Cleaning & Feature Engineering:**  
- Converted duration text to numeric format (minutes/seasons)  
- Extracted key attributes like main genre, country, and cast count  
- Created new features such as years since release  

🔹 **3. Exploratory Data Analysis (EDA):**  
- Visualized the proportion of Movies vs TV Shows 📊  
- Studied trends by release year, genre, and country 🌎  

🔹 **4. Model Building:**  
- Used **Random Forest Classifier** 🌲  
- Built a full preprocessing + modeling pipeline  
- Achieved strong classification accuracy  

🔹 **5. Evaluation:**  
- Accuracy Score ✅  
- Confusion Matrix 🔢  
- Classification Report 📈  

---

## 📂 Project Files

- Netflix_ML_Project_YashviVerma.ipynb → Main notebook  
- netflix_yashvi_banner.jpg → Project banner  
- netflix_model.joblib → Saved ML model (optional)  
- Netflix_Project_Presentation_YashviVerma.pptx → Project presentation (PowerPoint)  
- Netflix_Project_Presentation_YashviVerma.pdf → Project presentation (PDF)

---

## 🧩 Tech Stack  
💻 **Languages:** Python  
📚 **Libraries:** pandas, numpy, matplotlib, seaborn, scikit-learn, joblib  
🧠 **Model Used:** Random Forest Classifier  
📊 **Tools:** Jupyter Notebook  

---

## 📈 Key Insights  
✨ Movies dominate the Netflix catalog  
✨ Most content is produced in the US, India & UK  
✨ Drama and Comedy are top genres worldwide  
✨ Machine learning can accurately classify content types from metadata  

---

## 🧾 How to Run the Project  


# Step 1: Clone this repository
git clone https://github.com/<your-username>/netflix-ml-movie-vs-tvshow-classifier.git

# Step 2: Open the folder
cd netflix-ml-movie-vs-tvshow-classifier

# Step 3: Run the notebook
jupyter notebook Netflix_ML_Project.ipynb

---

💡 Future Improvements

🔸 Experiment with XGBoost or SVM for better accuracy

🔸 Try clustering to group similar content types

🔸 Build a dashboard (Power BI / Tableau) for interactive analysis

---

🏁 Conclusion

This project demonstrates how data analysis + ML can uncover meaningful insights from entertainment data.
It reflects strong understanding of feature engineering, model building, and evaluation techniques.

---

Made with Passion by Yashvi Verma ❤️

⭐ If you liked this project, don't forget to star the repo!
