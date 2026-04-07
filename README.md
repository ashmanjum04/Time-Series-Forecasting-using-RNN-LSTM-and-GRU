# 📈 Time Series Forecasting using RNN, LSTM, and GRU

## 📌 Problem Statement

The objective of this project is to forecast future values of a time series dataset using deep learning models such as RNN, LSTM, and GRU.

---

## 📊 Dataset

* Dataset used: **Monthly Milk Production Dataset**
* Contains:

  * Date (time index)
  * Milk production values

This is a univariate time series dataset.

---

## ⚙️ Approach

### 1. Data Preprocessing

* Converted date column into datetime format
* Set date as index
* Sorted data in chronological order
* Normalized data using scaling techniques (MinMaxScaler)

---

### 2. Train-Test Split

* Split data into training and testing sets
* Maintained time order (no shuffling)

---

### 3. Sequence Creation

* Converted data into sequences for model input
* Used previous time steps to predict next value

---

### 4. Model Building

Built and compared three deep learning models:

#### 🔹 RNN (Recurrent Neural Network)

* Basic sequential model for time series

#### 🔹 LSTM (Long Short-Term Memory)

* Handles long-term dependencies better than RNN

#### 🔹 GRU (Gated Recurrent Unit)

* Faster and simpler alternative to LSTM

---

### 5. Model Evaluation

Used regression metrics:

* MAE (Mean Absolute Error)
* RMSE (Root Mean Squared Error)
* MAPE (Mean Absolute Percentage Error)

---

## 📈 Results

Model Performance:

* **RNN**

  * MAE: 14.37
  * RMSE: 11.43
  * MAPE: 1.36

* **LSTM**

  * MAE: 37.40
  * RMSE: 31.55
  * MAPE: 3.73

* **GRU**

  * (similar evaluation performed)

👉 RNN performed better compared to LSTM and GRU for this dataset.

---

## 🔍 Key Insights

* Sequence-based models are effective for time series forecasting
* RNN performed better likely due to dataset simplicity
* LSTM and GRU are more useful for complex long-term dependencies
* Scaling is essential for neural network performance

---

## 🚀 Future Improvements

* Hyperparameter tuning for better performance
* Use larger datasets for improved generalization
* Try advanced models (Prophet, Transformer-based models)
* Add multivariate features

---

## 🛠️ Technologies Used

* Python
* Pandas, NumPy
* TensorFlow / Keras
* Scikit-learn
* Matplotlib

---

## 📌 Conclusion

This project demonstrates how deep learning models like RNN, LSTM, and GRU can be applied to time series forecasting. It highlights the importance of sequence preparation, scaling, and model comparison in predicting future trends.
