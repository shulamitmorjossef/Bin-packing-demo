# Bin Packing Algorithms Visualization

An interactive web-based tool designed to demonstrate and visualize classic solutions to the **Bin Packing Problem**. This project allows users to compare manual sorting with automated heuristics like **First Fit (FF)** and **First Fit Decreasing (FFD)**.

## Features

- **Interactive Drag & Drop:** Manually place items into bins with real-time capacity validation.
- **Random Item Generation:** Generate a set of items with varied sizes (0.1 to 0.6).
- **First Fit Algorithm:** Automatically packs items into the first available bin that can hold them.
- **FFD Algorithm:** Sorts items by size in descending order before applying the First Fit logic (demonstrating better efficiency).
- **Dynamic Bin Creation:** New bins are automatically created when no existing bin can accommodate an item.
- **Visual Feedback:** Color-coded items and height-proportional scaling for clear weight representation.

## The Algorithms Explained

### 1. First Fit (FF)
Items are processed in the order they appear. Each item is placed into the **first** bin that has sufficient remaining space. 
- **Complexity:** $O(n^2)$ in this implementation.

### 2. First Fit Decreasing (FFD)
The items are first **sorted** in descending order. Then, the First Fit algorithm is applied. This heuristic generally performs better than FF because it packs the "hardest" (largest) items first.
- **Complexity:** $O(n \log n)$ for sorting + $O(n^2)$ for packing.



## How to Use

1. **Download** the `index.html` file.
2. **Open** the file in any modern web browser (Chrome, Firefox, Edge, etc.).
3. **Generate Items:** Click "צור פריטים" to populate the pool.
4. **Compare:**
   - Run **First Fit** and count the bins.
   - Reset or return items to the pool.
   - Run **FFD** and observe how sorting reduces the number of bins needed.

## Technologies Used

- **HTML5** (Structure)
- **CSS3** (Modern UI & Flexbox layout)
- **JavaScript** (Algorithm logic & Drag-and-drop API)

---
*Created for educational purposes to simplify complex algorithmic concepts.*
