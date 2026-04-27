# Study Support LLM

## Overview
This project is a prototype of a Study Support LLM designed to help distracted university students during study sessions. The system provides support through study planning, refocusing after distraction, and session reflection.

The goal of the project is to demonstrate how a pretrained large language model can assist students in maintaining focus and improving study habits without relying on strict blocking tools.

---

## Features

### Study Plan Generation
Generates a structured study plan based on:
- subject
- available study time
- exam deadline
- weak topics
- common distractions

### Refocus Support
Provides short, supportive responses when the user gets distracted and helps them restart studying with a small, actionable step.

### Session Reflection
Generates a reflection at the end of a study session, including:
- what went well
- what should improve
- the first task for the next session

---

## Technologies Used
- Python
- Google Colab
- Hugging Face Transformers
- Microsoft Phi-3.5 Mini Instruct (pretrained LLM)

---

## How It Works
User input is converted into structured prompts, which are sent to the pretrained model. The model generates responses using prompt engineering to ensure outputs are concise, supportive, and practical.

The prototype includes three main functions:
- generate_study_plan()
- generate_refocus_response()
- generate_reflection()

---

## Setup and Usage
1. Open the notebook in Google Colab
2. Run all cells in order
3. Modify inputs in the test cells if needed
4. View generated outputs directly in the notebook

---

## Repository Structure
study-support-llm/
- study_support_phi3.ipynb
- README.md
- 20268072.pdf

---

## Limitations
- Relies on user-reported distraction
- Responses may vary between runs
- No automatic detection of distraction

---

## Author
Arda Yüksel  
Student ID: 20268072