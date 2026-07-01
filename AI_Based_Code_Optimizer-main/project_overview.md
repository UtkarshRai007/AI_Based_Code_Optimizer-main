# AI-Based Code Optimizer: Project Overview

Welcome to the **Smart Static Code Analyzer**! This document explains in simple terms how the project works, its overall flow, and the various features under the hood.

---

## 🌊 Overall Flow

The overall goal of this project is to take C-like source code written by a user in their browser, analyze it instantly for structural, logical, and syntax errors, and display the results on a beautiful dashboard. 

Here is the step-by-step journey of your code:

1. **Input (Frontend):** You type C-like code into the code editor on the web interface and click "⚡ Analyze".
2. **Transportation:** The frontend sends your code to the Python Flask backend server via a `POST /analyze` request.
3. **Phase 1: Lexical Analysis (Lexer):** The backend reads your code character by character and groups them into meaningful chunks called "Tokens" (like Keywords, Identifiers, Numbers, Operators).
4. **Phase 2: Syntax Analysis (Parser):** The backend takes those tokens and ensures they form valid sentences based on C-grammar rules. It builds a tree structure called the "Abstract Syntax Tree" (AST).
5. **Phase 3: Semantic Analysis:** The analyzer walks through the AST to check for logical mistakes (e.g., using a variable that hasn't been declared).
6. **Phase 4: External Checks & Metrics:** The system checks your code against the real GCC compiler and `pycparser`, while also calculating metrics like AST depth and token count.
7. **Output (Frontend):** All these results are packaged into a JSON response, sent back to your browser, and rendered into gorgeous tables, graphs, and cards!

---

## ✨ Features & How They Work

### 1. The Lexer (Tokenizer)
* **What it does:** Breaks raw text down into recognizable pieces. For example, `int x = 10;` becomes the tokens: `[KEYWORD: int]`, `[IDENTIFIER: x]`, `[OPERATOR: =]`, `[NUMBER: 10]`, `[SYMBOL: ;]`.
* **How it's implemented:** In `lexer.py`, regular expressions (Regex) are used to match patterns in the string. As it scans the text, it categorizes each word or symbol and keeps track of line numbers for error reporting.

### 2. The Parser & AST Builder
* **What it does:** Checks if the tokens follow the rules of the language. It ensures you didn't write something like `int = x 10;`. If the grammar is correct, it builds an Abstract Syntax Tree (AST)—a hierarchical representation of your code.
* **How it's implemented:** In `parser.py`, a "Recursive Descent Parser" looks at the current token and decides what grammar rule applies (like an Assignment or a Declaration). It creates Python objects (from `ast_nodes.py`) for each piece of code, nesting them inside each other to form a tree.

### 3. Semantic Analyzer
* **What it does:** Catches logical bugs that the grammar checker missed. For example:
  - Using a variable before assigning a value to it (Uninitialized use).
  - Declaring a variable but never using it (Unused variable).
  - Writing code after a `return` statement (Unreachable code).
  - Infinite loops (e.g., a `while` loop condition that never changes).
* **How it's implemented:** In `semantic/analyzer.py`, the code "walks" through the AST. It uses a **Symbol Table** (a dictionary tracking all declared variables and their scope). When it visits a variable usage, it checks the Symbol Table to ensure it was declared. If it finds a mistake, it flags an Error or Warning and even suggests an Auto-Fix!

### 4. GCC & Pycparser Integration
* **What it does:** Acts as a strict double-check. It passes your code to real, industry-standard C compilers/parsers to see if they find any errors.
* **How it's implemented:** The backend uses Python's `subprocess` module to run `gcc -fsyntax-only` in the background on your code. If GCC spits out an error, it captures that output and sends it back to the UI.

### 5. AI Code Optimizer 🤖
* **What it does:** Acts as your personal coding assistant. It suggests ways to make your code less complex, less bulky, and removes unused variables, ultimately providing a better version of your code.
* **How it's implemented:** When you click "AI Optimize", the frontend sends your code to the `/optimize` backend route. The backend uses the `g4f` Python package to securely contact a free Large Language Model (LLM). It feeds the LLM a prompt containing your code and specific instructions, then streams the smart suggestions directly back to your screen.

### 6. The Interactive UI
* **What it does:** Makes the tool fun to use! It features code syntax highlighting, clickable AST tree visualizations, error popups, and detailed metric cards.
* **How it's implemented:** Built with standard HTML, Vanilla JavaScript, and beautiful CSS styling. It heavily utilizes the `fetch` API to communicate with the backend smoothly without reloading the page, and dynamically updates the Document Object Model (DOM) to render the results into tabs and interactive SVG graphs.
