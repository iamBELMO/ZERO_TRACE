# ZERO_TRACE — Cybersecurity Puzzle Simulator

**BELMO LABS · Educational browser game**

[Play the demo](https://iambelmo.github.io/ZERO_TRACE/) · [Developer portfolio](https://iambelmo.github.io/)

ZERO_TRACE is an Arabic cyberpunk puzzle game with 20 simulated missions, including fictional routing, terminal, cipher, circuit and memory challenges. It is for education and entertainment; it does not perform real intrusions.

## Features

- Twenty mission definitions with objectives and hints.
- Responsive Arabic right-to-left interface.
- Browser-based progress storage using localStorage.

## Architecture

| File | Responsibility |
| --- | --- |
| index.html | Application screens and controls |
| style.css | Responsive styling |
| app.js | Mission definitions, puzzle logic and progress state |
| favicon.svg | Project identity |

## Run locally

Clone the repository or download its source, then open index.html in a modern browser. No package installation is required. Alternatively, run `python3 -m http.server 8000` and visit http://localhost:8000/.

## Verification and scope

The source contains 20 mission definitions and localStorage-based saving. A fresh browser run and end-to-end tests were not performed during this documentation update.

## بالعربية

ZERO_TRACE لعبة تعليمية عربية من BELMO LABS تضم 20 مهمة وألغازًا في بيئة محاكاة خيالية، تعمل داخل المتصفح وتحفظ تقدم اللاعب محليًا.

Developed by Mohammad Belal Zaqaibeh (BELMO).
