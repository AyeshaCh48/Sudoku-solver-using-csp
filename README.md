# Sudoku Solver using CSP, AC-3, and Backtracking

An intelligent Sudoku Solver built using Artificial Intelligence concepts and Constraint Satisfaction Problems (CSP). The project solves Sudoku puzzles efficiently using AC-3, Backtracking, Forward Checking, and MRV heuristic.

---

## Features

- Solves Sudoku puzzles of multiple difficulty levels
- Uses CSP (Constraint Satisfaction Problem) modeling
- Implements AC-3 Algorithm for constraint propagation
- Uses Backtracking Search for solving
- Applies Forward Checking to reduce search space
- Uses MRV (Minimum Remaining Values) heuristic
- Tracks recursive calls and failures

---

## Technologies Used

- Python 3
- Artificial Intelligence Algorithms
- Constraint Satisfaction Problems (CSP)

---

## Project Structure

```bash
24F-0621_4F_AIAss05/
│
├── main.py
├── easy.txt
├── medium.txt
├── hard.txt
├── veryhard.txt
├── comments.txt
└── README.md
```

---

## How It Works

The Sudoku puzzle is modeled as a CSP where:

- Each cell is treated as a variable
- Domains contain possible values from 1–9
- Constraints ensure no repetition in rows, columns, or 3×3 grids

The solver first applies AC-3 to reduce domains and then uses Backtracking with MRV and Forward Checking to find the solution efficiently.

---

## Input Format

Sudoku puzzles are stored in text files.

Example:

```text
530070000
600195000
098000060
800060003
400803001
700020006
060000280
000419005
000080079
```

`0` represents empty cells.

---

## Run the Project

```bash
python main.py
```

---

## Sample Output

```text
--- Solving easy.txt ---
534678912
672195348
198342567
859761423
426853791
713924856
961537284
287419635
345286179

Calls: 15 | Failures: 2
```

---

## AI Concepts Used

- Constraint Satisfaction Problems (CSP)
- Arc Consistency (AC-3)
- Backtracking Search
- Forward Checking
- Heuristic Search (MRV)

---

## Future Improvements

- Add GUI support
- Add visualization of solving steps
- Support different Sudoku sizes
- Improve performance with advanced heuristics

## Conclusion

This project demonstrates how Artificial Intelligence techniques can efficiently solve logical problems like Sudoku using CSP and search algorithms.
