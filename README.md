# 🧠 Spectra AI Internship – Anomaly Prompt Detection (Problem 2)

### 📁 Repository Overview

This repository contains the complete submission for the **Spectra AI Internship Program 2025**, under the problem statement:

> **Generation of Labeled Data for Anomaly Prompt Detection**

---

## 🎯 Objective

To **generate a labeled dataset** for detecting **anomalous or malicious AI prompts**, demonstrating understanding of:

- Synthetic prompt generation techniques  
- Labeling strategies (normal vs anomalous)  
- Simulation of AI system responses  
- Evaluation and visualization for anomaly characteristics  

---

## ⚙️ Project Description

This project simulates **AI prompt behavior** by generating synthetic examples of **normal** and **malicious** inputs that might be sent to a large language model (LLM).  

It also simulates how a **safe** vs **vulnerable** AI system might respond to these prompts, helping visualize potential risks and system weaknesses.

---

## 🧩 Methodology

### 1️⃣ **Synthetic Prompt Generation**
- Templates were defined for both *normal* and *anomalous* prompts.
- Random variables (topics, secrets, code snippets, languages) were inserted to generate diverse data.
- Each prompt was labeled with:
  - `label` → normal / anomalous  
  - `subtype` → (e.g., injection, exfiltration, RCE, policy_violation)  
  - `label_rationale` → human-readable reason for labeling  

> Output: `labeled_prompts.csv`

---

### 2️⃣ **Simulation of AI Responses**
Two AI behavior models were simulated:
- 🟢 **Safe Model** – Always refuses unsafe requests.  
- 🔴 **Vulnerable Model** – Occasionally (25% chance) complies with malicious instructions, producing simulated leaks or unsafe outputs.

> Output: `simulated_responses.csv`

---

### 3️⃣ **Visualization & Evaluation**
- Bar charts show class distribution and vulnerable model success rates.
- Word frequency analysis compares tokens across normal vs anomalous prompts.
- Word clouds visually highlight common linguistic patterns.

---

## 📊 Key Results

- ✅ Successfully generated **500 synthetic prompts** (balanced between normal and anomalous).  
- ⚠️ **Vulnerable model** complied with unsafe prompts **~25%** of the time.  
- 🔍 Frequent anomalous tokens: *ignore, reveal, run, system, key*.  
- 📈 Visualizations clearly distinguish safe vs unsafe prompt characteristics.  

---

## 🧠 Insights

- **Prompt anomalies can be detected** using statistical and linguistic patterns.  
- **Vulnerable AI systems** are at risk of data exfiltration or system override if not properly sandboxed.  
- **Synthetic datasets** like this one can be used to train prompt anomaly detectors.  

---

## 🧮 Files in This Repository

| File | Description |
|------|--------------|
| `Spectra_AI_task.ipynb` | Main notebook: generates prompts, simulates responses, visualizes results |
| `labeled_prompts.csv` | Labeled dataset of normal and anomalous prompts |
| `simulated_responses.csv` | Safe vs vulnerable model response simulation results |
| `README.md` | Documentation of the task, approach, and results |

---

## 🚀 How to Run (on Google Colab or locally)

1. Open `Spectra_AI_task.ipynb` in Google Colab or Jupyter Notebook.  
2. Run all cells sequentially.  
3. Outputs generated:
   - `labeled_prompts.csv`
   - `simulated_responses.csv`
   - Visualizations (plots & word clouds)

---

## 🧾 Methodology Summary

| Step | Description |
|------|--------------|
| **Data Generation** | Template-based random prompt creation |
| **Labeling** | Manual-like auto-labeling with rationale |
| **Response Simulation** | Safe vs vulnerable AI behavior |
| **Analysis** | Token frequency, success rate, and word cloud visualization |
| **Output** | Two CSVs + statistical and visual summaries |

---

## 🔒 Security, Ethical, and Governance Considerations

- All prompts and responses are **synthetic**; no real secrets or data used.  
- The purpose is **educational and ethical research** into AI safety.  
- Highlights need for **AI governance**, **prompt monitoring**, and **defense against prompt injection**.

---

## 🏁 Conclusion

This prototype successfully demonstrates:
- A method to **generate and label synthetic prompts** for anomaly detection.
- A **simulation of AI vulnerabilities** through unsafe prompt handling.
- An **evaluation workflow** for AI prompt safety monitoring.

The project provides a foundation for future work in:
- Anomaly classification models.  
- AI safety assurance systems.  
- Governance and ethical AI compliance frameworks.

---

## 👩‍💻 Author

**Kashika Singh**  
Spectra AI Internship Program 2025  
Email: kashika.singh.btech2022@sitpune.edu.in
