# JavaScript and Python Exercises

## Overview

A collection of standalone JavaScript and Python exercises. The JavaScript scripts cover strings and terminal input; the Python scripts solve number puzzles using the included input files.

## Topics

| Script | What it does | Input |
| --- | --- | --- |
| [`palindrome.js`](palindrome.js) | Checks a phrase for a palindrome, ignoring case and punctuation | Phrase in the source file |
| [`number.js`](number.js) | Runs a guessing game with hints and up to ten attempts | Interactive terminal |
| [`simple_calculator.js`](simple_calculator.js) | Performs repeated arithmetic with undo | Interactive terminal |
| [`work.py`](work.py) | Computes the final position and zero crossings on a circular dial | [`answer.txt`](answer.txt) |
| [`work2.py`](work2.py) | Sums numbers made up of two identical halves within the given ranges | [`answer2.txt`](answer2.txt) |
| [`work2_2.py`](work2_2.py) | Extends the range exercise to patterns repeated two or more times | [`answer2.txt`](answer2.txt) |

See [`assignment.txt`](assignment.txt) for additional JavaScript project ideas, not all of which are implemented here.

## Tech Stack

- Node.js for JavaScript; npm and `prompt-sync` for the two interactive scripts.
- Python 3 and its standard library for the file-based exercises.

## How to Practice

Run the scripts individually from the repository root. If `prompt-sync` is not already available, run `npm ci` to install the locked dependencies.

```bash
node palindrome.js          # Prints true for the included phrase
node number.js              # Enter guesses from 1 to 100
node simple_calculator.js   # Enter an operator and operand; type exit to quit
```

Run the guessing game and calculator in a real terminal: `prompt-sync` needs a TTY, so piping input does not work. There is no automated test suite; use `node palindrome.js` as a quick smoke check, then change the phrase to try a non-palindrome.

Run the Python scripts from the repository root so they can find their input files:

```bash
python3 work.py
python3 work2.py
python3 work2_2.py
```

## Why This Project Exists

Small exercises make it easier to transfer familiar problem-solving techniques between languages. Try tracing the same loop, string check, or arithmetic rule in JavaScript and Python to see what changes and what stays the same.
