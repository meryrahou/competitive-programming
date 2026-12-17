# Competitive Programming Repository During Python Track @A2SV

Welcome to my Competitive Programming Repository! 
This repository contains solutions to problems , devided into two folders :


### Python Track

- Solutions written in Python for various algorithmic problems.

### Codeforces

- Solutions specifically for Codeforces contests and problems.


These problems come from LeetCode and HackerRank as part of the A2SV remote program.

## Context

Solutions written between January and October 2024 while following the A2SV Python Track (remote program), then Codeforces practice. All solutions are in Python 3.

## Contents

| Folder | Files | Description |
|--------|-------|-------------|
| `Python Track/` | 60 | LeetCode and HackerRank exercises from the Python Track: Python basics (print, lists, dictionaries, string split/join, list comprehensions) and early algorithm problems (two sum, bubble sort, majority element, longest common prefix, missing number, …). `test.py` is a scratch file for list indexing. |
| `codeforces/` | 24 | Codeforces problems, named `<Letter>_<Problem_Title>.py` (e.g. `A_Theatre_Square.py`, `C_Cellular_Network.py`, `K_Topological_Sort.py`) |

## How to run

There are three kinds of files:

- **LeetCode** (files with `class Solution`): paste the class into the LeetCode editor for that problem. To run locally, add the imports LeetCode provides (e.g. `from typing import List`) and call the method yourself.
- **HackerRank** (files that write to `os.environ['OUTPUT_PATH']`, e.g. `diagonal_diff.py`, `compare_triplet.py`): HackerRank sets that variable; locally, set it yourself:

  ```bash
  OUTPUT_PATH=/dev/stdout python3 "Python Track/diagonal_diff.py" < input.txt
  ```

- **Codeforces and simple scripts** (files reading `input()`): run directly and pass the test input on standard input:

  ```bash
  python3 codeforces/A_Theatre_Square.py < input.txt
  ```

## Status

Completed — archived (read-only).
