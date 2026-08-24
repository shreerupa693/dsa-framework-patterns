# dsa-framework-patterns
# 🚀 My DSA Framework & Pattern Repository

Welcome to my personal code repository! Instead of just memorizing dry algorithmic solutions, I use this space to map classic Data Structures and Algorithms (DSA) to **real-world software features**.

## 🧠 The Universal Framework I Follow
For every problem in this repository, I write down three things before writing any code:
1. **Edge Cases**: Identifying boundaries that could crash the app.
2. **Trackers**: Selecting the right variables or data structures.
3. **Step Rules**: Outlining the exact action that happens on every iteration.

---

## 🛠️ Completed Projects

### 1. Social Media Auto-Drafts System
* **Pattern Used**: Fixed-Size Queue (Array manipulation)
* **Real-World Use Case**: Simulates how apps like X (Twitter) or Instagram auto-save your last 3 post edits while discarding older ones to optimize memory.
* **Core Logic**: Uses a dynamic list that tracks length and kicks out the item at index `0` when capacity exceeds 3 elements.

### 2. Text Editor Undo Feature
* **Pattern Used**: Stack (Last-In, First-Out)
* **Real-World Use Case**: How standard text processors handle `Ctrl + Z` actions.

---

## 💻 How to Run the Code
To run any of the scripts locally, make sure you have Python installed, then run:
```bash
python social_media_drafts.py
```
