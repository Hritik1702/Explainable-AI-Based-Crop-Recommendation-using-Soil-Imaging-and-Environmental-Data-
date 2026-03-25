
---

##  Datasets Used

### 1. Soil Image Dataset
-  Source: Kaggle  
-  https://www.kaggle.com/datasets/jayaprakashpondy/soil-image-dataset  
-  Description:
  - Contains labeled images of different soil types:
    - Black Soil
    - Red Soil
    - Alluvial Soil
    - Clay Soil  
-  Used for:
  - CNN feature extraction  
  - Soil classification  

---

### 2. Crop Recommendation Dataset
-  Source: Kaggle  
-  https://www.kaggle.com/datasets/atharvaingle/crop-recommendation-dataset  
-  Features:
  - Nitrogen (N)
  - Phosphorus (P)
  - Potassium (K)
  - Temperature
  - Humidity
  - pH
  - Rainfall  
-  Target:
  - Crop label (rice, maize, coconut, etc.)  

-  Used for:
  - Training XGBoost crop prediction model  

---

##  Technologies Used

- Python  
- TensorFlow / Keras (ResNet50)  
- Scikit-learn  
- XGBoost  
- SHAP & LIME  
- OpenWeather API  
- Pandas, NumPy, Matplotlib  

---

##  Workflow

1. Upload soil image  
2. Extract features using CNN  
3. Predict soil type  
4. Map soil type → NPK values  
5. Fetch real-time weather data  
6. Combine features  
7. Predict crop using XGBoost  
8. Explain prediction using SHAP & LIME  

---

## 📈 Explainable AI (XAI)

###  SHAP
- Global feature importance  
- Local explanation of predictions  


---

## 🧪 Example Output
