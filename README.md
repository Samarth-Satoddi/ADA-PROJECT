# 🧩 Automated Sudoku Solver — ADA Project

![C](https://img.shields.io/badge/Core-C%20(Backtracking)-00599C?style=for-the-badge&logo=c&logoColor=white)
![Python](https://img.shields.io/badge/API-Python%20Flask-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/Frontend-HTML%20%7C%20CSS%20%7C%20JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

An **Analysis and Design of Algorithms (ADA)** project that solves any valid 9×9 Sudoku puzzle using a **Backtracking algorithm in C**, connected through a **Python Flask REST API**, and presented in a responsive, dark-themed, glassmorphic web interface with **step-by-step visualization**.

---

## ✨ Features

- **⚡ Instant Solve (C Backend):** Compiles to a native binary (`-O3`) and solves puzzles via recursive backtracking in milliseconds.
- **▶️ Visual Solve & Speed Control:** Animates every recursive placement and backtrack on the grid with a customizable speed slider (*Slow* to *Fast*).
- **🌳 Backtracking Visualizer:** Live step counter, progress bar, recursion-depth view, and decision log explaining each move.
- **📊 Solver Statistics:** Tracks algorithm name, execution time, steps tried, backtracks, estimated difficulty (*Easy / Medium / Hard / Expert*), and status.
- **🛡️ Live Board Validation:** Checks for row, column, and 3×3 subgrid conflicts via `POST /validate` before solving.
- **⌨️ Interactive Input:** Supports keyboard entry (`1`–`9`), arrow-key navigation, `Backspace`/`0` to clear, and an on-screen virtual keypad.
- **🔁 Automatic Python Fallback:** If the compiled C binary isn't present, the Flask server seamlessly falls back to a built-in Python backtracking solver (which also reports exact step, backtrack, and recursive call counts).
- **📋 Sample Puzzle Loader & Reset:** One-click sample loading and instant board clearing.

---

## 🏗️ Architecture & Data Flow

The application uses a decoupled three-tier architecture:

```mermaid
flowchart LR
    A["Frontend\n(HTML / CSS / JS)"] -- "POST /solve\n(9×9 JSON matrix)" --> B["Flask REST API\n(backend/app.py)"]
    B -- "stdin\n(81 integers)" --> C["C Solver Binary\n(sudoku_solver.c)"]
    C -- "stdout\n(Solved JSON)" --> B
    B -- "HTTP 200 JSON\n(+ stats)" --> A
    B -. "Fallback if binary missing" .-> D["Python Solver\n(solve_sudoku_py)"]
```

---

## 🛠️ Tech Stack

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Core Solver** | C (GCC / MinGW-w64) | High-speed recursive backtracking solver |
| **Backend API** | Python 3.10+, Flask, Flask-CORS | Serves static files, validates input, bridges stdin/stdout to C binary |
| **Frontend UI** | HTML5, CSS3, Vanilla JavaScript | Glassmorphic dark UI, grid interaction, step-by-step visualizer |

---

## 📁 Project Structure

```text
ADA-PROJECT/
├── .gitignore
├── README.md
└── SudokuSolver/
    ├── README.md                 # Detailed setup & Viva preparation guide
    ├── requirements.txt          # Python dependencies (Flask, flask-cors, werkzeug)
    ├── backend/
    │   ├── app.py                # Flask API server & C subprocess bridge
    │   └── sudoku_solver.c       # C backtracking Sudoku solver
    └── frontend/
        ├── index.html            # Main UI layout, controls & stats panels
        ├── style.css             # Dark glassmorphic styling & animations
        └── script.js             # Grid interaction, API calls & visual solver
```

---

## 🚀 Getting Started

### 1. Prerequisites

- **Python 3.10+** (on Windows, check *"Add Python to PATH"* during installation)
- **GCC compiler** (optional if you only want the Python fallback, recommended for the C backend)
  - Windows: install [MSYS2](https://www.msys2.org/) (`winget install MSYS2.MSYS2`), then run `pacman -S mingw-w64-ucrt-x86_64-gcc` and add `C:\msys64\ucrt64\bin` to `PATH`.
  - macOS / Linux: install via Xcode Command Line Tools or `sudo apt install gcc`.

### 2. Clone & Install Dependencies

```bash
git clone https://github.com/Samarth-Satoddi/ADA-PROJECT.git
cd ADA-PROJECT/SudokuSolver
pip install -r requirements.txt
```

### 3. Compile the C Solver

**Windows (PowerShell):**
```powershell
gcc -O3 -o backend/sudoku_solver.exe backend/sudoku_solver.c
```

**macOS / Linux:**
```bash
gcc -O3 -o backend/sudoku_solver backend/sudoku_solver.c
```

### 4. Run the Application

```bash
python backend/app.py
```

Open your browser at **http://127.0.0.1:5000**, click **Load Sample**, and choose **Instant Solve** or **Visual Solve**.

---

## 🔌 API Reference

### `POST /solve`
Solves a 9×9 Sudoku grid (`0` represents an empty cell).

**Request:**
```json
{
  "board": [
    [5, 3, 0, 0, 7, 0, 0, 0, 0],
    [6, 0, 0, 1, 9, 5, 0, 0, 0]
  ]
}
```

**Response (Success):**
```json
{
  "solvedBoard": [[5, 3, 4, ...], ...],
  "stats": {
    "algorithm": "Backtracking",
    "time": 0.012345,
    "steps": 0,
    "backtracks": 0,
    "recursiveCalls": 0,
    "difficulty": "Medium",
    "status": "Solved"
  }
}
```

> **Note:** `steps`, `backtracks`, and `recursiveCalls` are populated when the Python fallback solver runs. The C binary prioritizes raw speed and returns the solved board directly.

### `POST /validate`
Checks the current grid for duplicate values in any row, column, or 3×3 subgrid.

**Response:**
```json
{
  "valid": true,
  "reason": "Grid is currently valid (no conflicts detected)."
}
```

---

## 🧠 Algorithm & Complexity Analysis

The solver implements **recursive backtracking**:

1. **Find an empty cell** (`0`) using `findEmptyCell()`. If none exists, the puzzle is solved.
2. **Try digits `1`–`9`** for that cell.
3. **Validate constraints** via `isValid()`: the digit must be unique in its **row**, **column**, and **3×3 subgrid**.
4. **Recurse** to solve the remaining cells.
5. **Backtrack** by resetting the cell to `0` if no valid completion exists, then try the next digit.

| Metric | Complexity | Notes |
| :--- | :--- | :--- |
| **Time (Worst Case)** | $O(9^m)$ | $m$ = number of empty cells; constraint pruning makes real-world runs sub-millisecond in C |
| **Space (Auxiliary)** | $O(m)$ | Recursive call stack depth (at most 81 frames for a 9×9 grid) |

---

## 📚 Documentation

For a step-by-step Windows setup walkthrough, VS Code build task configuration, and **Viva Q&A** notes, see [SudokuSolver/README.md](SudokuSolver/README.md).

---

## 📄 License

This project was created for academic purposes (ADA Course Project, 2026).
