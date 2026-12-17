# CI2026_lab3

Lab 3 of the Computational Intelligence course at Politecnico di Torino (2026): Children in a Circle.

## The problem

Each child has 20 yes/no features. The children stand in a circle, so the last child is next to the first one. The goal is to order them so that neighbours are as different as possible. The difference between two children is the Hamming distance, the number of features that differ.

The score adds up the differences between neighbours and counts each pair twice, as in the course code. With 30 children and 20 features the highest possible score is 1200.

## What the notebook does

- Creates 5 random children (`seed(42)`) and prints the difference between every pair.
- Exhaustive search: with Child0 fixed there are (n-1)! = 24 orders. The best circle scores 120.
- Hill climbing: start from a random order, swap two random children, and keep the swap if the score does not drop. It reaches the same 120 in a few steps.
- 30 children: there are about 8.8 × 10^30 orders, so only hill climbing is used, with 5 random restarts of 5,000 steps each.

## Results with 30 children

| | Score |
|---|---|
| A random order | 624 |
| Runs 1 to 5 | 804, 800, 816, 796, 812 |
| Best run | 816 |
| Upper bound | 1200 |

Children are compared by `id()`, so the hill-climbing results change a little every time the notebook is run.

## Change to the class code

`normalize` keeps a single direction for a circle and its reverse. The version from class compared the first child with the second, which does not always pick the same direction. This version compares the first child with the last one.

## Running it

Open `Lab3_solution.ipynb` in Jupyter or Google Colab. It needs Python 3.9 or later and uses only the standard library.
