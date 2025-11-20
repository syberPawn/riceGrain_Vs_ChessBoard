# Rice on a Chessboard — Python Visualization of Exponential Growth

This project visualizes the famous *"Rice and Chessboard"* story using Python.  
The idea is simple:  
Place **1 grain of rice** on the first square of a chessboard, then **double it on each square** all the way to the 64th.

This repository contains the Python code, Jupyter Notebook, and images used to compute:
- the number of grains on each square  
- the total grains  
- the weight of the grains (based on real rice weight: 0.02 g per grain)  
- visualizations of the chessboard with grain counts and equivalent weights  

---

## 📚 Background — The Story

The inventor of chess asked the king for a very humble reward:

> “Place 1 grain of rice on the first square.  
> Double it on each square until you reach the 64th.”

The king laughed — it sounded trivial.  
But exponential growth doesn’t stay small for long.

This project explores the real mathematical consequences of that request.

---

## 📈 What This Project Shows

### ✔ Number of grains per square  
Calculated using the formula:

```python
2**(square_index)
