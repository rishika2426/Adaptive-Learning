# Adaptive AI-Powered Learning Assessment & Practice Tool

## Overview
This project is a prototype of an **Adaptive AI-based Assessment and Practice Platform** designed to help students like *Sanga and Shyam* get personalized insights into their learning gaps. Instead of labeling students as *weak* or *excellent*, this tool diagnoses their strengths and weaknesses across four learning fundamentals:

- **Listening skills** (concentration during lessons)
- **Grasping power** (comprehension ability)
- **Retention power** (memory during home revision)
- **Practice application** (applying concepts in different situations)

The system dynamically adjusts question difficulty, generates personalized practice, and produces diagnostic reports for students, teachers, and parents.

---

## Features
- Adaptive assessment flow (difficulty increases/decreases based on answers).
- Identification of learning gaps across fundamentals.
- Personalized practice sessions by difficulty or mixed chapters.
- Diagnostic reports with per-fundamental accuracy.
- Exportable JSON report for students/teachers.
- Lightweight static prototype (HTML + React via CDN).

---

## Deliverables
- **GitHub Repo Structure (this project)**
- **Documentation**: approach, architecture, tech stack
- **Demo Video (7–8 min script included in repo)**

---

## How to Run
1. Clone/download this repo.
2. Open `index.html` in a modern browser (no server required).
3. Start an assessment, attempt questions, and view reports.

---

## Tech Stack
- **Frontend**: React (via CDN), JSX transpiled with Babel, Tailwind-like styling.
- **Data**: JSON dataset of aptitude questions tagged by difficulty and fundamentals.
- **Algorithm**: Simple heuristic adaptive rule (correct → level+1, incorrect → level-1).
- **Future Upgrade**: Replace with IRT (Item Response Theory), Knowledge Tracing, or Reinforcement Learning.

---

## Authors
Prototype generated for **Hack-A-Thon: Education for AI (Think+)**.
