<div align="center">

# DSA Coursework

**Data structures and algorithms in pure Python, from loops and patterns to sorting, searching, linked lists, queues, trees and graphs.**

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=flat-square&logo=python&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-none-2ea44f?style=flat-square)
![Progress](https://img.shields.io/badge/progress-25%20days%20%2B%203%20projects-7aa2f7?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)

[Overview](#-course-overview) · [Content](#-content-structure) · [Progress](#-progress-tracker) · [Getting started](#-getting-started)

</div>

## 📖 Table of Contents
- [📚 Course Overview](#-course-overview)
- [📅 Content Structure](#-content-structure)
- [📋 Progress Tracker](#-progress-tracker)
- [🚀 Getting Started](#-getting-started)
- [📝 Requirements](#-requirements)
- [🔧 How to Contribute](#-how-to-contribute)
- [📄 License](#-license)

## 📚 Course Overview

This repository contains DSA learning materials organized by **daily topics** from fundamentals (loops, conditionals) through sorting and searching to linked lists, stacks, queues, trees, heaps and graph algorithms.

**Total: 25 days + 3 projects.** Every file is plain Python with example input and output, and none needs a package install.



## 📅 Content Structure

### Day 1 - Loops & Number Operations
- **loop_simple.py** - For/while loops: Print 1-N, even/odd, sum N, sum even
- **number_simple.py** - Basics: even/odd check, max/min 3 nums, prime/Armstrong/perfect check

### Day 2 - Conditional Statements
- **if else.py** - if/else/elif, nested, logical (AND/OR), membership operators

### Day 3 - Counting Problems
- **counting.py** - Count even/odd 1-N, digits, primes, vowels/consonants, chars, sum digits, reverse num

### Day 4 - Pattern Printing
- **pattern.py** - Star/num right triangle, reverse num triangle, upside-down num triangle

### Day 5 - String Manipulation
- **counting.py** - Count vowels, reverse string *(Note: shares filename with Day 3)*

### Day 6 - Prime Numbers
- **prime number.py** - Optimized prime check (2 to √n), user input, main guard

### Day 7 - Array Basics
- **evenarray.py** - Count evens in array, max in unknown-size array

### Day 8 - Analysis & Prefix
- **palindrome.py** - String palindrome (linear time)
- **prefix.py** - Prefix sum array O(n)
- **time and complexity.py** - Big-O tutorial: O(1), O(n), O(n²) examples

### Day 9 - Intro Search/Sort
- **counting -ve.py** - Count negatives in array
- **counting.py** - Advanced counting
- **linear.py** - Linear search
- **selection sort.py** - Selection sort O(n²)

### Day 10 - Bubble Sort
- **bubblesort.py** - Iterative bubble sort (asc/desc), swap counter
  - Ex: [8,4,2,6] → swaps printed

### Day 11 - Insertion Sort & Shifts
- **Insertion sort** - In-place insertion sort O(n²)
  - Ex: [12,11,13,5,6] → sorted
- **counting the shifts**, **input,output** - Shift analysis for sorts

### Day 12 - Quick Sort Components
- **partition** - Lomuto partition + Quickselect kth smallest
  - Ex: [7,10,4,3,20,15], k=3 → 4 (modifies array in-place)

### Day 13 - Merge Sort
- **Merge sort** - Recursive merge sort O(n log n), stable, separate merge fn
  - Ex: [5,2,4,1] → [1,2,4,5]

### Day 14 - Binary Search
- **Binary search** - Iterative O(log n) on sorted array (index or -1)
  - Ex: 90 in [10,20,30,40,50] → -1

### Day 15 - Searching in a Rotated Array
- **search.py** - Binary search on a rotated sorted array in O(log n)
  - Ex: target 6 in [4,5,6,7,0,1,2] → index 2

### Day 16 - Singly Linked List
- **linkedlist.py** - Insert at beginning/end, delete from beginning/end, search and display

### Day 17 - Linked List Cycles
- **.py** - Linked-list operations plus cycle creation and cycle detection

### Day 18 - Circular Linked List
- **circular.py** - Insert (beginning, end, position), delete (beginning, end, value) and display

### Day 19 - Stack
- **.py** - Stack class with push, pop and peek

### Day 20 - Stack Applications
- **.py** - Balanced-parentheses check and removing outer parentheses

### Day 21 - Queue Reversal
- **.py** - Reverse a queue using a stack

### Day 22 - Circular Queue
- **.py** - Fixed-size circular queue

### Day 23 - Deque
- **.py** - Deque operations (insert, delete, peek), a palindrome check and reversing the first k elements of a deque

### Day 24 - Trees and Heaps
- **.py** - Binary tree node count, height and level-order traversal; `heapq` max-heap and `heapify` examples, k-largest, k-smallest and heap sort

### Day 25 - Graphs and Array Techniques
- **.py** - BFS (plain and weighted), Dijkstra's shortest path with a heap, two-pointer and sliding-window problems (two sum, longest unique substring), permutations, coin change, and a binary search for a peak element

> Days 17 and 19–25 are stored as `.py` inside each day's folder, so they show as hidden files on macOS and Linux. Use `ls -a` to see them.
>
> Some day files keep earlier exercises inside commented-out blocks (`'''`). Days 23 and 24 are entirely commented out, and in Day 25 only the peak-element search runs as-is. Uncomment a block to run it.

### Projects - Real-World Apps
- **attendancetracker.py** - Dict-based attendance (add/view records)
- **expenses.py** - Expense tracker (add/view items)
- **fee_calculator.py** - Fee calc with discounts (>90 marks: -₹5,000 off AI course ₹50,000)

## 📋 Progress Tracker

| Day      | Topic                  | Status |
|----------|------------------------|--------|
| 1        | Loops/Numbers          | ✅     |
| 2        | Conditionals           | ✅     |
| 3        | Counting               | ✅     |
| 4        | Patterns               | ✅     |
| 5        | Strings                | ✅     |
| 6        | Primes                 | ✅     |
| 7        | Arrays                 | ✅     |
| 8        | Analysis/Prefix        | ✅     |
| 9        | Linear/Selection       | ✅     |
| **10**   | **Bubble Sort**        | **✅** |
| **11**   | **Insertion/Shifts**   | **✅** |
| **12**   | **Quick Components**   | **✅** |
| **13**   | **Merge Sort**         | **✅** |
| **14**   | **Binary Search**      | **✅** |
| 15       | Rotated-array search   | ✅     |
| 16       | Linked list            | ✅     |
| 17       | List cycles            | ✅     |
| 18       | Circular linked list   | ✅     |
| 19       | Stack                  | ✅     |
| 20       | Stack applications     | ✅     |
| 21       | Queue reversal         | ✅     |
| 22       | Circular queue         | ✅     |
| 23       | Deque                  | ✅     |
| 24       | Trees and heaps        | ✅     |
| 25       | Graphs and techniques  | ✅     |
| Projects | Real-world Apps        | ✅     |

## 🚀 Getting Started

1. **Clone:**
   ```bash
   git clone https://github.com/MacharlaNagamanojreddy/DSA-coursework.git
   cd DSA-coursework
   ```

2. **Run examples** (Python 3.8+):
   ```bash
   # Early days (1-9)
   python3 "Day 1/loop_simple.py"
   # ... see README for full list
   
   # Sorting & Search (10-14)
   python3 "Day10/bubblesort.py"
   python3 "Day11/Insertion sort"
   python3 "Day12/partition"   # quickselect demo
   python3 "Day13/Merge sort"
   python3 "Day14/Binary search"
   
   # Linked lists, stacks and queues (15-23)
   python3 Day16/linkedlist.py
   python3 Day18/circular.py

   # Projects
   python3 projects/attendancetracker.py
   python3 projects/expenses.py
   python3 projects/fee_calculator.py
   ```

## 📝 Requirements
- Python 3.8+ (no pip installs needed)

## 🔧 How to Contribute
1. Fork repo
2. `git checkout -b feature/amazing-feature`
3. `git commit -m "feat: add amazing feature"`
4. Push & open PR

## 📄 License
[MIT License](https://opensource.org/licenses/MIT)

---

**👤 Author:** Macharla Nagamanojreddy  
[![GitHub](https://img.shields.io/badge/GitHub-Profile-black?logo=github)](https://github.com/MacharlaNagamanojreddy)  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-blue?logo=linkedin)](https://www.linkedin.com/in/nagamanoj-reddy-8a9888258/)

