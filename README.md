# Basic Knowledge-Based System

**Student:** [Fredrick Kisenge]
**Reg No:** [671056]

## Project Overview
This project implements a simple Knowledge-Based System (KBS) in Python. It demonstrates **Inference Chaining**, where the result of one rule triggers the next rule.

## Logic Implementation (Originality)
I extended the basic example by adding a secondary rule to create a logical chain:

1.  **Fact:** `It is raining`
2.  **Rule 1:** IF `It is raining` THEN `The ground is wet`
3.  **Rule 2:** IF `The ground is wet` THEN `The grass is green`

**Result:** The system successfully infers that **The grass is green** solely based on the initial fact that it is raining.

## How to Run
1.  Open `kbs.ipynb`.
2.  Run all cells.
3.  Observe Step 1 and Step 2 in the output to see the facts being discovered sequentially.