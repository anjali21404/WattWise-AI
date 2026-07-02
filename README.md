# EcoBudget – WattWise AI Chatbot 🌿

A Streamlit-based AI chatbot that provides **personalized electricity consumption analysis, bill estimation, budget tracking, and eco-friendly energy recommendations** using **Google Gemini 2.5 Flash**.

---

# Project Overview

EcoBudget helps users understand their household electricity consumption by combining deterministic energy calculations with Google's Gemini AI.

Users can simply describe their appliances in natural language, upload electricity bills, voice notes, or appliance images, and receive personalized energy analysis, budget insights, and recommendations for reducing electricity costs.

Three core capabilities in one interface:

1. **Energy Calculator** — Calculates monthly electricity usage, electricity bill, and CO₂ emissions.
2. **Budget Tracker** — Compares electricity expenses with monthly income and household expenses.
3. **AI Energy Advisor** — Provides personalized energy-saving suggestions powered by Google Gemini.

---

# Features

- 💬 Natural Language Input — Describe appliances conversationally (e.g. *"My AC is 1200W for 6 hours"*).
- 🧠 Multi-turn Session Memory — Remembers appliances, electricity rate, income, and expenses.
- ⚡ Per-Appliance Energy Breakdown — Monthly kWh, electricity cost, and CO₂ emissions.
- 💰 Budget Analysis — Calculates electricity expenses, total spending, and monthly savings.
- 📈 Top Energy Consumer Detection — Identifies the appliance consuming the most electricity.
- ☀️ Solar Size Recommendation — Suggests an approximate solar system size.
- 🎤 Voice Input Support — Upload WAV or MP3 files for automatic transcription.
- 🖼 Appliance Image Analysis — Detects appliance type and estimates wattage.
- 📄 Bill / Specification Analysis — Extracts useful information from electricity bills and specification files.
- 🔄 Session Reset — Clears conversation history and stored memory.

---

# Tech Stack

| Layer | Tools |
|--------|-------|
| Frontend / UI | Streamlit |
| LLM | Google Gemini 2.5 Flash |
| AI SDK | google-generativeai |
| Image Processing | Pillow (PIL) |
| NLP | Python + Regular Expressions |
| Data Handling | JSON |
| Programming Language | Python 3 |

---

# How It Works

### Energy Calculation Engine

- Monthly kWh = (Wattage ÷ 1000) × Hours × 30
- Monthly Cost = kWh × Electricity Rate
- CO₂ Emissions = kWh × 0.82 kg CO₂/kWh
- Solar Size = Monthly kWh ÷ (30 × 4 Peak Sun Hours)

---

# Session Memory

The chatbot maintains an in-session memory that stores:

- Appliances and wattage
- Daily usage hours
- Electricity rate
- Monthly income
- Household expenses
- Previous energy calculations
- Budget summaries

This allows the chatbot to generate personalized recommendations instead of generic responses.

---

# Regex + Gemini Hybrid Design

The application combines deterministic calculations with LLM reasoning.

- Regex extracts appliance names, wattage, hours, electricity rate, income, and expenses.
- Python performs electricity and budget calculations.
- Gemini generates personalized recommendations based on the calculated values and stored session memory.

---

# Project Structure

```text
EcoBudget-WattWise/
│── ecoapp.py
│── requirements.txt
│── README.md
│── images/
│     ├── home.png
│     ├── upload.png
│     ├── energy.png
│     ├── budget.png
│     └── conversation.png
```

---

# Setup & Usage

### 1. Clone the repository

```bash
git clone https://github.com/<username>/EcoBudget-WattWise.git

cd EcoBudget-WattWise
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Add your Gemini API Key

```python
API_KEY = "YOUR_GEMINI_API_KEY"
```

Or use an environment variable.

### 4. Run the application

```bash
streamlit run ecoapp.py
```

---

# Requirements

- streamlit
- google-generativeai
- pillow

---

# Application Preview
<img width="1080" height="606" alt="image" src="https://github.com/user-attachments/assets/1b94c6ff-7ce5-4a72-93b6-17a984cda009" />

---

### Conversation

<img width="1878" height="886" alt="image" src="https://github.com/user-attachments/assets/55ec48f3-82f0-4760-83ea-4d8fd16d7ebf" />

<img width="1863" height="836" alt="image" src="https://github.com/user-attachments/assets/7d550546-4e11-4900-bddb-d4495389d8f9" />

<img width="1855" height="818" alt="image" src="https://github.com/user-attachments/assets/d3beb63d-0d7a-4848-9d4b-07c04d1179b3" />

<img width="1391" height="808" alt="image" src="https://github.com/user-attachments/assets/6c7985e6-2b15-48b2-991d-00c9e03be1cf" />

---


- Cloud deployment

---
