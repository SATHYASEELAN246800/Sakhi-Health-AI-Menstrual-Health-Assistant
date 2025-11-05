
# ✅ **Sakhi Health AI — Menstrual Health Assistant (Free Hugging Face + Riff Build)**

**Live App:** [https://sathyaseelan6381.riff.works/sakhi-health-ai](https://sathyaseelan6381.riff.works/sakhi-health-ai)
**Riff Workspace:** [https://riff.new/projects/flat-sparkling-quintet-32j7/preview](https://riff.new/projects/flat-sparkling-quintet-32j7/preview)

---

## 🌸 **Project Overview**

**Sakhi Health AI** is a multilingual (English + Tamil), privacy-first menstrual-health assistant built entirely using:

✅ **Free Hugging Face Spaces** (Gradio)
✅ **Open-source AI models** (LLM, Whisper, IndicTrans)
✅ **Riff Vibe-Coding** (UI, workflows, dashboard, database, auth)

The app helps girls & women track symptoms, understand risks, get emotional support, and receive cycle guidance — designed especially for **rural & community health settings**.

---

## 🎯 **Core Features**

### ✅ 1. **Symptom Analysis + Risk Classification**

* Converts user text/voice into structured health insights.
* Categorizes symptoms into **Low / Medium / High Risk**.
* Uses open models + free datasets:
  [https://huggingface.co/datasets/gjyotk/Menstrual-Health-Awareness-Dataset](https://huggingface.co/datasets/gjyotk/Menstrual-Health-Awareness-Dataset)

Model example:
[https://huggingface.co/abhirooptambe/period-pain-classifier](https://huggingface.co/abhirooptambe/period-pain-classifier)

---

### ✅ 2. **AI Chatbot (FAQ + Emotional Support + Myth Busting)**

* Powered by free lightweight LLMs:

  * [https://huggingface.co/google/flan-t5-small](https://huggingface.co/google/flan-t5-small)
  * [https://huggingface.co/google/flan-t5-base](https://huggingface.co/google/flan-t5-base)
* Gives friendly, safe guidance with built-in disclaimers.

---

### ✅ 3. **Voice Input (Tamil + English)**

* Whisper ASR converts speech → text:

  * [https://huggingface.co/openai/whisper-tiny](https://huggingface.co/openai/whisper-tiny)
  * [https://huggingface.co/vasista22/whisper-tamil-medium](https://huggingface.co/vasista22/whisper-tamil-medium)

Perfect for rural users who prefer voice over typing.

---

### ✅ 4. **Cycle Prediction (Period Forecasting)**

* Predicts upcoming cycle windows using:

  * [https://huggingface.co/google/t5-small](https://huggingface.co/google/t5-small)
* Includes rule-based fallback for minimal data.

---

### ✅ 5. **Multilingual Education (EN ↔ TA)**

* Uses IndicTrans2 for high-quality Tamil translations:
  [https://huggingface.co/ai4bharat/indictrans2-en-ta](https://huggingface.co/ai4bharat/indictrans2-en-ta)

Includes:

* Hygiene guidance
* Nutrition tips
* PCOS awareness
* Pain management

---

### ✅ 6. **Triage System (Doctor / Self-care Decision)**

Based on symptoms + AI output:

* **🔴 High Risk:** Immediate doctor visit
* **🟠 Medium Risk:** Monitor & consult if needed
* **🟢 Low Risk:** Normal cycle variation

All outputs include: **“Educational only — not medical advice.”**

---

### ✅ 7. **Health Worker Dashboard (Admin Portal)**

Built using Riff workflows:

* Role-based login
* Anonymized user data
* Trend charts
* CSV export
* Alerts for high-risk cases

---

## 🧩 **Technical Architecture**

### **Frontend (Riff)**

* Mobile-first responsive UI
* Pages:
  ✅ Symptom Checker
  ✅ Voice Input
  ✅ Chatbot
  ✅ Cycle Predictor
  ✅ Dashboard

### **Backend (Riff)**

* API routes → Hugging Face Space
* Free DB (Supabase / Firebase)
* Notification route (optional free SMTP/Twilio sandbox)
* Error handling + retry logic

### **Hugging Face Space (Gradio)**

Handles:

* ASR
* NLP
* Classification
* Translation
* Chatbot
* Triage Logic

Files:

* `/app/app.py`
* `requirements.txt`
* `README`

---

## 🔗 **Model Links Used**

| Feature                | Model                                                                                                                                                  |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| ASR Tamil/English      | [https://huggingface.co/openai/whisper-tiny](https://huggingface.co/openai/whisper-tiny)                                                               |
| Tamil ASR              | [https://huggingface.co/vasista22/whisper-tamil-medium](https://huggingface.co/vasista22/whisper-tamil-medium)                                         |
| Chatbot                | [https://huggingface.co/google/flan-t5-small](https://huggingface.co/google/flan-t5-small)                                                             |
| Translation            | [https://huggingface.co/ai4bharat/indictrans2-en-ta](https://huggingface.co/ai4bharat/indictrans2-en-ta)                                               |
| Symptom Classification | [https://huggingface.co/abhirooptambe/period-pain-classifier](https://huggingface.co/abhirooptambe/period-pain-classifier)                             |
| Dataset                | [https://huggingface.co/datasets/gjyotk/Menstrual-Health-Awareness-Dataset](https://huggingface.co/datasets/gjyotk/Menstrual-Health-Awareness-Dataset) |

---

## 🔐 **Privacy & Safety**

* Default **anonymous user mode**
* Stores only non-sensitive metadata
* Full consent page
* No medical diagnosis — only educational insights
* HF Spaces use **ephemeral storage** → no long-term logs

---

## 🚀 Deployment Setup

### **1. Hugging Face Space**

* Create a Space → Gradio template
* Add `app.py`, `requirements.txt`
* Add model dependencies from the links above

### **2. Riff Setup**

* Paste the master prompt
* Auto-generate workflows
* Connect Riff API → HF Space API
* Add Supabase/Firebase for DB
* Deploy via Riff

### **3. Connect Everything**

* Test ASR → classifier → triage
* Enable admin dashboard
* Enable multilingual pages

---

## ✅ **Project Status**

✅ Deployed
✅ Fully functional
✅ All features running with **free HF models + free Riff workflows**

Live App: [https://sathyaseelan6381.riff.works/sakhi-health-ai](https://sathyaseelan6381.riff.works/sakhi-health-ai)

---

## 🤝 **Contributions**

Open to improvements, datasets, fine-tuning, UI enhancements, and multilingual expansions.

---

## 📜 License

Open-source — free for educational and community use.

---
