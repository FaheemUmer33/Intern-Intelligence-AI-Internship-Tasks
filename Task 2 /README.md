# 🤖 Task 2: Intent Classification with Fine-Tuned BERT

## 📋 Project Overview
This project implements an **Intent Classification System** using a fine-tuned BERT model.  
The system can automatically classify user queries into relevant intents such as flight booking, playing music, checking weather, etc.  
It is enhanced with a **Gradio Chat Interface** for interactive predictions with human-readable outputs.

---

## 📁 Dataset
- **Source**: ATIS-style intent dataset (reformatted for Hugging Face)  
- **Columns**:
  - `text`: The input query (e.g., *"Book me a flight to New York"*)  
  - `intent`: The corresponding label (e.g., *book_flight*)  

---

## 🛠️ Tech Stack
- **Python** 🐍  
- **Transformers** (Hugging Face)  
- **PyTorch**  
- **Datasets** (Hugging Face)  
- **Gradio** (for the chatbot interface)  

---

## ⚙️ Implementation Steps
1. **Load and Explore Dataset**  
   - Loaded dataset from Hugging Face (`Estwld/intent_classification`).  
   - Checked data distribution and class counts.  

2. **Preprocessing**  
   - Tokenized text using BERT tokenizer.  
   - Encoded intent labels.  

3. **Model Training**  
   - Fine-tuned a `bert-base-uncased` model using Hugging Face Trainer.  
   - Optimized with cross-entropy loss and AdamW optimizer.  

4. **Evaluation**  
   - Evaluated on the test set using accuracy, precision, recall, and F1-score.  
   - Verified predictions with sample test queries.  

5. **Deployment with Gradio**  
   - Built an interactive **chat interface** using Gradio.  
   - Predictions are shown in a **human-friendly format** with top intent highlighted and alternative predictions listed.  

---

## 🚀 Usage

### 1️⃣ Install Dependencies
```bash
pip install torch transformers datasets gradio



2️⃣ Train / Fine-Tune Model

Run the training script to fine-tune BERT:

python train_intent.py



3️⃣ Launch Gradio App
python step_13_gradio_chat_app.py



4️⃣ Try Example Queries

"Book me a flight to New York"

"Play some relaxing music"

"What's the weather today?"

"Cancel my order immediately"

💻 Gradio Interface

Top Intent 🎯: Highlighted with confidence score.

Other Predictions 🔎: Listed with percentages.

Chat-style interface: Allows continuous interaction.

📊 Results

The fine-tuned model successfully predicts intent with reasonable accuracy.

Sample predictions:

"Book me a flight to New York" → book_flight (92%)

"Play some relaxing music" → play_music (87%)

"What’s the weather like in Islamabad?" → weather (90%)

🌟 Features

Fine-tuned BERT-based classifier.

Handles multi-class intent prediction.

Interactive Gradio chatbot interface.

Human-readable results with emoji and confidence scores.

📌 Future Improvements

Add confidence bar visualization for predictions.

Support multi-intent queries.

Deploy as a web service (FastAPI/Flask + Docker).

🏆 Outcome

A complete Intent Classification Assistant that combines fine-tuned LLMs with a user-friendly chatbot interface for real-world applications like virtual assistants and customer support.