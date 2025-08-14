# Smart_grid-real-time-monitoring# 

## 📌 Overview
This project predicts **electricity demand** in real-time for smart grids and detects unusual consumption patterns (anomalies).  
By forecasting future load, it helps power companies:
- Avoid **overproduction** (waste)
- Prevent **underproduction** (blackouts)
- Improve **grid stability** and **cost efficiency**

## 🚀 Features
- **Time-series forecasting** using LSTM neural networks
- **Live predictions** updated every second in Colab
- **Anomaly detection** using Isolation Forest
- **Interactive visualization** of historical, predicted, and anomaly data
- **Scalable pipeline** for integrating with real-world smart meters

## 📂 Dataset
We use the **[Smart Grid Real-Time Load Monitoring Dataset](https://www.kaggle.com/datasets/ziya07/smart-grid-real-time-load-monitoring-dataset)** from Kaggle.

**Dataset includes:**
- Timestamp (`timestamp`)
- Load consumption values (`load`)
- (Optional) Additional features: voltage, current, power factor


## 🛠 Tech Stack
- **Python** (Pandas, NumPy, Matplotlib)
- **Machine Learning**: TensorFlow/Keras, Scikit-learn
- **Colab** for development
- **Kaggle API** for dataset download

## 📜 Project Workflow
1. **Data Collection** – Fetch data from smart meters (Kaggle dataset for this project)
2. **Data Preprocessing** – Clean missing values, create time features, normalize values
3. **Model Training** – Train LSTM to forecast future load
4. **Prediction** – Use the last 24 readings to predict the next reading
5. **Anomaly Detection** – Identify unusual spikes/drops in load
6. **Visualization** – Plot actual, predicted, and anomaly points
7. **Live Simulation** – Continuously update predictions every second

## 📊 Example Output
![Prediction Graph](output_graph_example.png)  
- **Blue line** → Actual load  
- **Orange dashed line** → Predicted load  
- **Red dots** → Anomalies detected

