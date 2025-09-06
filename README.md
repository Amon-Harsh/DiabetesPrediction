# Diabetes Prediction Web App

This is a simple **machine learning + Flask web app** that predicts whether a patient has diabetes based on some health details like age, BMI, glucose level, etc.

---

## What this project does
- Trains a few ML models (Logistic Regression, Random Forest, KNN, Gradient Boosting)
- Saves the models and a scaler for preprocessing
- Uses the **Gradient Boosting model** by default in the web app
- Lets you enter patient details in a form and get an instant prediction with confidence score
- Shows results nicely on a web page

---

## How it works
1. **Train the models**
   - Run `train_model.py` to preprocess the data, train different models, and save them.
   - You’ll get `.joblib` files for each model plus a `scaler.joblib`.

2. **Start the Flask app**
   - Run `app.py` to start the web app.
   - Open `http://127.0.0.1:5000/` in your browser.

3. **Enter patient details**
   - Fill out the form (age, gender, BMI, HbA1c, glucose level, etc.)
   - Submit it.

4. **See the result**
   - The app shows if the patient has diabetes or not, with a confidence percentage.

---

## Example
**Input (Form):**
- Age: 45
- BMI: 29.5
- HbA1c Level: 7.2
- Blood Glucose Level: 180
- Hypertension: Yes
- Heart Disease: No
- Smoking History: Former

**Output (Result Page):**
- "The model predicts that the patient HAS DIABETES."
- Confidence: **92.4%**

---

## 🛠 Built With
- Python
- Flask
- scikit-learn
- pandas & numpy
- joblib

---

## Future Ideas
- Add PDF report download
- Deploy online (Heroku / Render)
- Store patient history
- Use deep learning models

---

## Acknowledgements
Dataset: [Diabetes Prediction Dataset (Kaggle)](https://www.kaggle.com/datasets/iammustafatz/diabetes-prediction-dataset)
Thanks to scikit-learn and Flask for making ML + web apps so fun!
