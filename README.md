# Wumpus-world-ai-agent
# 🏛️ Wumpus World — Propositional Logic Agent (CNF + Resolution)

A fully interactive **Web-based Wumpus World simulation** powered by a **Knowledge-Based Agent** that uses **Propositional Logic**, **CNF (Conjunctive Normal Form)**, and **Resolution Refutation** to make intelligent decisions in an uncertain environment.

---

## 🚀 Overview

This project implements a **logic-driven AI agent** that navigates a dynamic grid world containing hidden hazards such as **Pits** and a **Wumpus**.

The agent:

* Receives **percepts** (Breeze, Stench, Glitter)
* Updates its **Knowledge Base (KB)** in CNF form
* Uses **Resolution Refutation** to infer safe and dangerous cells
* Moves autonomously using logical reasoning

---

## 🧠 Core Concepts

* **Propositional Logic**
* **Conjunctive Normal Form (CNF)**
* **Resolution Refutation**
* **Knowledge-Based Agents**
* **Inference under uncertainty**

---

## 🎮 Features

### 🌐 Web-Based GUI

* Interactive grid visualization (4×4 to 8×8)
* Color-coded cells:

  * 🟢 Safe (proven)
  * 🔴 Dangerous (inferred)
  * ⚪ Unknown
* Icons for:

  * 🧙 Agent
  * 🕳️ Pit
  * 👹 Wumpus
  * 🟡 Gold

---

### 📡 Real-Time Percepts

* 💨 Breeze (near pit)
* 💀 Stench (near Wumpus)
* ✨ Glitter (gold detected)
* 💥 Bump (wall collision)

---

### ⚙️ Logic Engine

* CNF clause generation from percepts
* Unit propagation for simplification
* Full **Resolution Refutation algorithm**
* Proof-by-contradiction for inference

---

### 🤖 Intelligent Agent

* Chooses **safe unvisited cells first**
* Uses logic to evaluate unknown cells
* Avoids confirmed dangers
* Takes calculated risks when necessary
* Supports **Auto-Navigation (AI Mode)**

---

### 📊 Metrics Dashboard

* Total moves
* Inference steps
* Safe cells discovered
* Dangerous cells identified
* Knowledge Base clause count
* Score tracking

---

### 🧾 Debug & Trace Panels

* **Knowledge Base Log**

  * TELL / ASK / INFER steps
* **CNF Resolution Trace**

  * Clause additions
  * Resolution steps
  * Contradiction detection (⊥)

---

## 🧩 How It Works

### 1. Knowledge Representation

Each cell is represented using propositional variables:

* `P_r_c` → Pit at (r,c)
* `W_r_c` → Wumpus at (r,c)
* `¬P_r_c`, `¬W_r_c` → Safe from hazards

---

### 2. CNF Conversion

Percepts are converted into CNF rules:

* Breeze ⇒ `(P₁ ∨ P₂ ∨ ...)`
* No Breeze ⇒ `(¬P₁ ∧ ¬P₂ ∧ ...)`
* Stench ⇒ `(W₁ ∨ W₂ ∨ ...)`
* No Stench ⇒ `(¬W₁ ∧ ¬W₂ ∧ ...)`

---

### 3. Resolution Refutation

To prove a statement:

1. Assume its negation
2. Add to KB
3. Resolve clauses
4. If **empty clause (⊥)** is derived → statement is TRUE

---

### 4. Decision Making

The agent determines:

* ✅ Safe cell → if `¬Pit ∧ ¬Wumpus` proven
* ❌ Dangerous → if `Pit` or `Wumpus` proven

---

## 🕹️ Controls

| Action       | Key    |
| ------------ | ------ |
| Move Up      | ↑ / W  |
| Move Down    | ↓ / S  |
| Move Left    | ← / A  |
| Move Right   | → / D  |
| Auto Mode    | Button |
| New Game     | Button |
| Reveal World | Button |

---

## 🛠️ Tech Stack

* **HTML5**
* **CSS3 (Custom UI + Animations)**
* **Vanilla JavaScript (ES6+)**

No external frameworks required.

---

## 📦 Setup & Usage

1. Clone the repository:

```bash
git clone https://github.com/your-username/wumpus-world-agent.git
```

2. Open the project:

```bash
cd wumpus-world-agent
```

3. Run:

* Open `wumpus_world-logic.html` in your browser

---

## 🎯 Learning Outcomes

* Understanding **logical inference systems**
* Implementing **CNF and resolution algorithms**
* Designing **knowledge-based agents**
* Building **interactive web-based AI simulations**

---

## 📸 Screenshots
<img width="959" height="499" alt="wumpus" src="https://github.com/user-attachments/assets/010ee739-9107-4350-a5ba-e823544a1381" />
<img width="958" height="482" alt="agent" src="https://github.com/user-attachments/assets/adfabec1-39f2-4a07-a904-2a16aabcdc4c" />
<img width="350" height="284" alt="pit" src="https://github.com/user-attachments/assets/95b7ebe0-d2b2-4e3f-b046-40b8cde76375" />
<img width="827" height="410" alt="wam" src="https://github.com/user-attachments/assets/12e11d37-1063-499f-81f5-6ad1a273bc00" />
<img width="662" height="368" alt="gold" src="https://github.com/user-attachments/assets/97b188c0-e563-4c3c-a46a-0099ec5d7115" />

---


## 📜 License

This project is for academic purposes. You may modify and reuse with proper attribution.

---

## ⭐ Acknowledgment

Inspired by the classic **Wumpus World** problem from Artificial Intelligence (AI) literature.

---

> 💡 *This project demonstrates how logical reasoning can drive intelligent decision-making in uncertain environments.*
