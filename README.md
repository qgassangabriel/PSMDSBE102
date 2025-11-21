# PSMDSBE102
# 🌧️ RainCast Predictor

## 📚 Course Information
This project was developed as part of the **Predictive Modeling and Data Science (PSMDSBE102)** course.  
The course focuses on:
- Building machine learning models for real-world applications  
- Applying preprocessing techniques and feature engineering  
- Deploying models using interactive user interfaces (e.g., Streamlit)  
- Understanding end-to-end workflows from data generation to prediction  

---

## 📝 Project Summary
The **RainCast Predictor** is a rainfall prediction application built with **Python, scikit-learn, and Streamlit**.  

### 🔑 Key Features
- **Synthetic Weather Data Generation**  
  - Creates sample datasets with temperature, humidity, wind speed, precipitation, cloud cover, and pressure.  
  - Labels rainfall using rule-based heuristics.  

- **Preprocessing Pipeline**  
  - Handles missing values and feature scaling.  
  - Encodes categorical features (e.g., precipitation bins).  
  - Ensures clean, model-ready inputs.  

- **Machine Learning Model**  
  - Trained using `RandomForestClassifier` and `LogisticRegression`, but focuses on `LogisticRegression` at the latter part of the model.  
  - Predicts whether it will rain tomorrow (`Rain` vs `No Rain`).  
  - Provides probability scores for confidence.  

- **Streamlit User Interface**  
  - Interactive form for entering weather conditions.  
  - Dropdown for selecting location from a predefined list of cities.  
  - Information icons beside each field to guide valid input ranges.  
  - Displays user inputs and prediction results in a clean dashboard.  

---

## Contact Information
- Email: gladysannsangabriel@gmail.com
