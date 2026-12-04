# AI Usage Log

## Entry 1 — Week 1 Lab
- **Tool:** GitHub Copilot Chat
- **What I asked:** "Write a Python function average(grades) that returns the average of a list of numbers."
- **What it gave me:** A basic `average(grades)` function that returned `sum(grades) / len(grades)`.
- **What was wrong or missing:** It did not handle an empty list according to the lab rule (returning `0`), which caused a `ZeroDivisionError` (or returned `None` instead of `0`).
- **How I checked it:** I wrote unit tests in `test_grades.py` covering a normal list, a single grade, an empty list, and decimal grades, then ran `python -m pytest`.
- **What I changed:** I added an `if not grades: return 0` check at the start of `average(grades)` so all 4 tests pass, and verified I can explain every line.