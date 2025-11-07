# 🌐 Prim's Algorithm Visualizer

An interactive **graph-based visual simulation of Prim’s Minimum Spanning Tree (MST) Algorithm**, built using **React + HTML5 Canvas**.  
This tool allows users to **create graphs manually**, visualize MST formation **step-by-step**, pause and resume execution, control speed, and even **export results as TXT or PDF**.

🔍 Designed for students, educators, and anyone learning or teaching graph algorithms.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🖱️ Interactive Graph Builder | Click to add nodes, drag to connect edges, edit/remove easily |
| 🎯 Full MST Visualization | Shows visited nodes, MST edges, and current comparison edge |
| ⏯ Pause / Resume | Run algorithm in real time or control step-by-step |
| ⏩ 10× Speed Mode | Hold button to fast-forward algorithm execution |
| 🔁 Previous / Next Step | Manual navigation through algorithm states |
| 📊 Live Algorithm Table | Tracks `Visited`, `Distance`, `Previous` for each node |
| 📜 Export Results | Download **TXT** or **PDF (with graph screenshot + logs)** |
| ↔ Directed / Undirected Graph Support | Curved edges auto-drawn for reverse edges |
| 🧼 Reset Anytime | Clear graph & restart |
| 📱 Mobile Safety | App is desktop-only with responsive fallback screen |
| 🎥 Built-in Learning Panel | Includes video & reference resources |
| 👁 Modern UI | Glassmorphism, pastel color palette, animated transitions |

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|----------|
| **React (Vite/CRA)** | UI, state management |
| **HTML5 Canvas** | Dynamic graph rendering & animations |
| **jsPDF + html2canvas** | PDF export with canvas screenshot |
| **Tailwind-style classes + custom CSS** | UI styling & animations |
| **JavaScript (no external algorithm libs)** | Custom implementation of Prim’s Algorithm |

---

## 🚀 Getting Started

### 1️⃣ Clone the Repository
```sh
git clone https://github.com/YOUR_USERNAME/Prims-Algorithm-Visualizer.git
cd Prims-Algorithm-Visualizer
