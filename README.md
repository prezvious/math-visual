# Combinatorics Visualization App

An interactive, educational web application designed to visualize and explore fundamental concepts in combinatorics. This tool helps students, educators, and enthusiasts understand permutations, combinations, Pascal's Triangle, lattice paths, and the handshake problem through dynamic visualizations and real-time calculations.

## 🌟 Features

### 1. Pascal's Triangle
- **Interactive Generation**: Generate up to 20 rows of Pascal's Triangle.
- **Visual Highlighting**: Hover over cells to highlight the "parents" that sum to create the current value.
- **Tooltips**: View the specific calculation (e.g., `3 + 3 = 6`) for any cell.
- **Combinatorial Notation**: Displays both the numerical value and the equivalent combination formula $\binom{n}{k}$.

### 2. Lattice Paths
- **Grid Visualization**: Visualize paths on a grid from $(0,0)$ to $(x,y)$.
- **Dynamic Counting**: Calculates the total number of unique paths using combinations.
- **Path Rendering**: Draws sample valid paths on an HTML5 Canvas to illustrate movement constraints (Right and Down only).

### 3. Handshake Problem
- **Scenario Simulation**: Calculate the number of handshakes possible in a group of $n$ people.
- **Visual Graph**: Renders people as nodes and handshakes as connecting lines in a circular layout.
- **Formula Explanation**: Demonstrates the relationship $\binom{n}{2} = \frac{n(n-1)}{2}$.

### 4. Permutations & Combinations Calculator
- **Word Analysis**: Enter a word to calculate permutations based on its letters.
- **Duplicate Handling**: Automatically accounts for repeated letters (e.g., "BOOK" vs "CAT").
- **Detailed Breakdown**: Shows the factorial math behind the result ($\frac{n!}{k_1!k_2!...}$).
- **Copy Protection**: Prevents accidental copying of input to encourage manual entry/learning.

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Edge, Safari).
- No build tools or server required for basic usage.

### Installation & Running

#### Option 1: Direct Open
Simply open `index.html` in your web browser.
```bash
open index.html
# Or double-click the file in your file explorer
```

#### Option 2: Local Server (Recommended for Development)
To avoid CORS issues with local assets and ensure full functionality:
```bash
# Using Python 3
python -m http.server 8000

# Then visit http://localhost:8000
```

### Running Tests
The project includes automated verification scripts.

**Logic Tests (Node.js):**
Validates the core mathematical functions.
```bash
node test_logic.js
```

**UI Verification (Playwright):**
End-to-end testing of the visual interface.
```bash
# Ensure Playwright is installed
npm install -D @playwright/test
npx playwright install

# Run verification
python verify_app.py
```

## 📐 Mathematical Concepts Covered

- **Factorials ($n!$)**: The product of all positive integers less than or equal to $n$.
- **Combinations ($\binom{n}{k}$)**: Choosing $k$ items from a set of $n$ where order doesn't matter.
- **Permutations with Repetition**: Arranging items where some are identical.
- **Pascal's Identity**: $\binom{n}{k} = \binom{n-1}{k-1} + \binom{n-1}{k}$.
- **Graph Theory Basics**: Visualizing complete graphs ($K_n$) via the handshake problem.

## 🛠️ Tech Stack

- **HTML5**: Semantic structure and Canvas API for graphics.
- **CSS3**: Modern styling with Flexbox, Grid, CSS Variables, and responsive design.
- **JavaScript (ES6+)**: Vanilla JS for logic, DOM manipulation, and BigInt arithmetic for large numbers.
- **Playwright**: For end-to-end testing.

## 📁 Project Structure

```
├── index.html          # Main HTML structure
├── style.css           # Styles and animations
├── script.js           # Application logic and visualization
├── test_logic.js       # Unit tests for math functions
├── verify_app.py       # E2E UI tests
└── README.md           # This file
```

## 🎨 Usage Tips

- **Pascal's Triangle**: Try hovering over edge cells vs. inner cells to see how the "parents" change.
- **Lattice Paths**: Increase X and Y gradually; the number of paths grows exponentially!
- **Handshake**: Notice how the number of lines increases rapidly as you add people.
- **Permutations**: Type words with repeated letters (e.g., "MISSISSIPPI") to see how duplicates reduce the total count.

## 🤝 Contributing

Contributions are welcome! Feel free to:
1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

## 📄 License

This project is open source and available for educational purposes.

## 🐛 Known Issues & Limitations

- **Max Rows**: Pascal's triangle is limited to 20 rows to prevent performance degradation and overflow in standard number types (though BigInt is used where possible).
- **Canvas Rendering**: Extremely large lattice grids may slow down path rendering.
- **Browser Compatibility**: Designed for modern browsers; older versions of Internet Explorer are not supported.

---

*Created for educational purposes to make combinatorics accessible and visual.*
