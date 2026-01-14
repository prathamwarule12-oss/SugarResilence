# SugarResilience AI: Sugar Factory Live Risk Monitoring Dashboard

SugarResilience AI is a predictive maintenance system designed to monitor sugar factory machinery in real-time. By analyzing sensor data like torque and process temperature, the system predicts the probability of machine failure and triggers automated alerts to prevent downtime.

## 🚀 Features

* **Predictive Modeling**: Utilizes a `RandomForestClassifier` trained on industrial sensor data to predict machine failure.
* **Live Monitoring Dashboard**: Built with **Gradio**, featuring a simulated live data feed that updates every 5 seconds.
* **Automated Risk Assessment**: 
    * **SAFE**: Normal operation.
    * **MEDIUM RISK**: Suggests scheduled maintenance.
    * **HIGH RISK**: Triggers an immediate shutdown requirement and an audible alarm.
* **Interactive UI**: Displays torque, temperature, failure probability, and recommended actions in a clean web interface.

## 🛠️ Tech Stack

* **Language**: Python
* **Machine Learning**: Scikit-learn (Random Forest)
* **Data Handling**: Pandas, NumPy
* **Dashboard**: Gradio
* **Model Persistence**: Joblib

## 📊 Dataset Information

The model is trained on the `ai4i2020.csv` dataset, which includes features such as:
* **Air temperature [K]**
* **Process temperature [K]** (Used in model)
* **Rotational speed [rpm]**
* **Torque [Nm]** (Used in model)
* **Tool wear [min]**

The target variable is **Machine failure**, which identifies if the machine has failed based on several failure modes (TWF, HDF, PWF, OSF, RNF).

## ⚙️ Installation & Usage

1.  **Clone the repository**:
    ```bash
    git clone [https://github.com/YOUR_USERNAME/SugarResilience-AI.git](https://github.com/YOUR_USERNAME/SugarResilience-AI.git)
    cd SugarResilience-AI
    ```

2.  **Install dependencies**:
    ```bash
    pip install pandas numpy scikit-learn gradio joblib
    ```

3.  **Run the Dashboard**:
    Open the `SugarResilience.ipynb` notebook and run all cells. The Gradio interface will launch at `http://127.0.0.1:7881`.

## 📝 Model Performance
The current model utilizes **Torque** and **Process Temperature** as primary features, achieving an accuracy of approximately **96.7%** on the test set.

---
Developed as a solution for industrial resilience and smart manufacturing.
