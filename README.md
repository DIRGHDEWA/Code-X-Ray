# ⚡ Code-X-Ray

![Code-X-Ray Banner](https://via.placeholder.com/1200x400/0B1120/00F0FF?text=CODE-X-RAY)

**"Seeing through the Syntax, Optimizing the Logic."**

Code-X-Ray is an AI‑powered execution visualizer that transforms invisible program memory into a live, interactive map. Built for developers, CS students, and interview prep, it demystifies how Java code interacts with the JVM stack and heap – step by step, reference by reference.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![React](https://img.shields.io/badge/React-18-blue?logo=react)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-5.0-purple?logo=vite)](https://vitejs.dev/)
[![Tailwind](https://img.shields.io/badge/Tailwind-3.4-38BDF8?logo=tailwindcss)](https://tailwindcss.com/)

---

## 🧠 Why Code-X-Ray?

Standard debuggers show you **static values**. They don't reveal **dynamic relationships** – how references are shared, when objects become garbage, or why a mutation in one place affects another. Code-X-Ray visualizes the JVM's memory model in real time, turning abstract concepts into a tangible, interactive experience.

> **Perfect for:** Computer Science students, coding bootcamps, technical interviews, and anyone who wants to truly *see* their code think.

---

## ✨ Core Features

### 🔬 Real‑Time Memory Visualisation
- **Stack frames** appear as your methods are called.
- **Heap objects** materialise when `new` is invoked.
- **Reference edges** (pointers) link, multiply, and vanish – showing exactly when objects become eligible for garbage collection.

### 🧑‍🏫 AI Pedagogical Engine
- Every step is accompanied by a plain‑English explanation of **what the JVM is doing**.
- Understand *why* a value changed, not just *that* it changed.

### 🩺 Heal Engine (AI‑Powered Optimisation)
- One click analyses the current code for inefficiencies (e.g., `O(n²)` nested loops).
- Suggests and **injects an optimised version** (e.g., `HashSet` → `O(n)`).
- Side‑by‑side comparison of Time Complexity & Memory Efficiency scores.

### 🗂️ Multi‑View Analysis Panel
- **Analysis Tab** – Complexity metrics, test case status, and Heal results.
- **Console Tab** – Full JVM log output, updated live as you step.
- **Graph Tab** – Live heap object count & reference count plotted over execution time.

### 📤 Share Your Session
- **Copy Snapshot** – Full code, console output, metrics, and AI insight in one text block.
- **Export as PNG / PDF** – Capture the visualiser and console for reports or assignments.
- **Share via WhatsApp / Email** – One‑click links to collaborate.

### ⌨️ Interactive Code Editor
- Powered by **Monaco Editor** (the same engine as VS Code).
- Java syntax highlighting with a custom **cyberpunk theme**.
- Current execution line is highlighted as you step through the trace.

### 🧩 Resizable Panels
- Drag to adjust the width of the editor, visualiser, and analysis panel – tailor the layout to your workflow.

---

## 🏗️ Tech Stack

| Layer       | Technology                                                                 |
|-------------|----------------------------------------------------------------------------|
| **Frontend**| React 18 + Vite · Tailwind CSS · Monaco Editor · React Flow · Lucide Icons |
| **Backend** | Node.js (planned) · MongoDB Atlas (planned)                                |
| **AI**      | Gemini 1.5 Flash (simulated in current frontend demo)                      |
| **Export**  | html2canvas · jsPDF                                                        |

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v18 or later)
- npm or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/your-username/code-x-ray.git
cd code-x-ray

# Install dependencies
npm install

# Start the development server
npm run dev
