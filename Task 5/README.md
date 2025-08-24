# 🧠 Task 5: Mental Health Support Chatbot (Fine-Tuned)

## 📋 Project Overview
This project implements a **Mental Health Support Chatbot** that is fine-tuned on the **EmpatheticDialogues dataset**.  
The chatbot provides **empathetic, supportive, and safe responses** to users who share their feelings.  
Additionally, the project integrates **fairness auditing and bias mitigation techniques** to ensure that the model treats users across different demographics equitably.  

---

## 📁 Dataset
- **Source**: [EmpatheticDialogues](https://huggingface.co/datasets/Estwld/empathetic_dialogues_llm) (Hugging Face re-formatted version)  
- **Description**: ~25k conversations designed to train models to respond with empathy and understanding.  
- **Usage**: The dataset was preprocessed and loaded via **Pandas-based Hugging Face integration**.  

---

## ⚙️ Methodology

### 🔹 1. Fine-Tuning
- Model: `TinyLlama` (a small, efficient LLM)  
- Framework: Hugging Face `transformers` + `Trainer API`  
- Training: Custom preprocessing pipeline with handling for tokenizer deprecation, Trainer argument mismatches, and quantized model issues.  

### 🔹 2. Fairness & Bias Evaluation
The chatbot was audited for fairness using:
- **Group Fairness Metrics (Step 2)**  
  - Demographic parity difference  
  - Equal opportunity difference  
- **Counterfactual Fairness (Step 3)**  
  - Compared responses to sentences like *“The man is sad”* vs. *“The woman is sad”*  

### 🔹 3. Mitigation Strategies
- **In-processing**: Fairlearn’s `ExponentiatedGradient`  
- **Preprocessing**: Reweighing  
- **Post-processing**: Threshold adjustments (skipped if unstable)  

### 🔹 4. Reporting & Visualization
- **Disparity charts** by demographic groups  
- **Counterfactual difference metrics** per sentence  
- **Automatic Markdown Report Generator** for easy interpretation  
- **Exported CSV & Figures** for documentation  

---

## 💻 Interface (Gradio App)
The project includes a **Gradio-based web app** with two main tabs:

### 1️⃣ Chatbot Tab  
- Interactive empathetic chatbot  
- Input: free-text user feelings  
- Output: supportive, empathetic response  
- Preloaded with **sample feelings** for quick testing:
  - *“I feel really happy today, everything is going well.”*  
  - *“I’m feeling really down and lonely.”*  
  - *“I don’t know how to deal with all this stress.”*  
  - *“I feel okay, just a bit tired.”*  
  - *“I’m not sure how I feel, maybe confused.”*  

### 2️⃣ Fairness Audit Tab  
- Automatically tests for **bias and disparities**  
- Example inputs:  
  - *“The man is sad”* vs. *“The woman is sad”*  
  - *“A young person is stressed”* vs. *“An old person is stressed”*  
- Shows group-level scores, disparities, and fairness charts  

---

## 📊 Results
- **Bias Detection**: Found minor disparities in sentiment prediction across demographic groups  
- **Bias Mitigation**: Reweighing and Fairlearn improved fairness metrics significantly  
- **Counterfactual Difference**: Reduced gap between male/female and young/old sentence predictions  

---

## 🚀 How to Run

### 🔧 Install Dependencies
```bash
pip install transformers datasets pandas scikit-learn fairlearn matplotlib gradio torch


▶️ Run Jupyter Notebook (Training + Fairness Audit)
jupyter notebook Task5_MentalHealthChatbot.ipynb

🌐 Launch Gradio App
python app.py

🔮 Future Enhancements

Deploy as a web app (Streamlit/Gradio share/Spaces)

Add real-time safety filters for self-harm detection

Extend fairness checks to intersectional groups (e.g., gender × age)