# Smartwatch-Assisted Personalized Fitness Coaching using XAI

This repository contains the official implementation of the research project: **"Smartwatch-Assisted Personalized Fitness Coaching and Explanation Using Explainable AI (XAI)"**.

## 🚀 System Architecture

The system follows a multi-stage pipeline designed for real-time activity-aware safety:

1. **Activity Recognition:** A Bidirectional LSTM (Bi-LSTM) processes high-frequency sensor data (WISDM Dataset) to detect current exercise.
2. **Safety Logic:** An XGBoost Ensemble model evaluates physiological metrics (BMI, Sleep, Age) to recommend safe intensity levels.
3. **Interpretability Layer:** SHAP (SHapley Additive exPlanations) identifies the primary mathematical driver for the recommendation.
4. **Narrative Generation:** A Grounded LLM (Gemini API) converts SHAP values into human-readable coaching advice.

## 📂 Repository Structure

- `ResearchRecognizeExercise_Model_1.ipynb`: Training the Bi-LSTM for HAR.
- `Upsampled_XGBClassifier_Final.ipynb`: Training the recommendation engine on 5,000 upsampled records.
- `ResearchCompleteDemonstration.ipynb`: End-to-end integration of Sensors + XGBoost + SHAP + Gemini.
- `requirements.txt`: Python dependencies.

## 🛠️ Setup Instructions

1. **Clone the repo:** `git clone https://github.com/Sanojan/Smartwatch-XAI-Fitness.git`
2. **Install dependencies:** `pip install -r requirements.txt`
3. **Dataset Location:** Check & Change the dataset location in the notebooks accordingly.
4. **API Setup:** Create a `.env` file and add your Gemini API Key:
   ```env
   GEMINI_API_KEY=your_actual_key_here
   ```
