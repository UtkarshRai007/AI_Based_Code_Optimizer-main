# Add AI Code Optimization Feature

This plan outlines the steps to integrate an AI-powered code optimization feature into the Smart Static Code Analyzer. The feature will analyze the user's code for complexity, bulkiness, and unused variables, providing suggestions and corresponding optimized code using a free LLM API.

## User Review Required

> [!WARNING]
> **API Choice & Stability**
> You requested to use a "free api". There are two main ways to achieve this:
> 1. **`g4f` (GPT4Free) library**: This python package routes requests to various free web UIs (like Bing, You.com, etc.) without needing an API key. It is completely free and requires zero setup from you, but it can sometimes be unstable if those web providers change their interfaces.
> 2. **Gemini API / Groq API (Free Tier)**: These are official APIs that have extremely generous free tiers. They are highly stable and fast, but **you would need to create an account and provide a free API key**. 
> 
> **My recommendation**: I will proceed with using the **`g4f` library** so you don't have to provide any keys, as requested. However, if you prefer the stability of a free-tier official API (and are willing to paste a key), please let me know!

## Proposed Changes

### Backend (`app.py`)
- **[MODIFY] `app.py`**: 
  - Install and import the `g4f` package.
  - Add a new route `POST /optimize`.
  - The route will take the current `code` as input and construct a prompt asking the LLM to:
    - Lower complexity.
    - Reduce bulkiness.
    - Identify unused variables.
    - Provide the optimized code.
  - Call `g4f.ChatCompletion.create()` (or a similar free text-generation API) and return the response to the frontend.

### Frontend (`templates/index.html` & `static/style.css`)
- **[MODIFY] `templates/index.html`**:
  - Add an **"🤖 AI Optimize"** button next to the "⚡ Analyze" button.
  - Add a new tab in the output panel (e.g., "AI Optimizer") to display the results.
  - Add JavaScript function `optimizeCode()` to handle the button click, show a loading state, call `/optimize`, and render the AI's markdown/text response beautifully.
- **[MODIFY] `static/style.css`**:
  - Add styling for the new AI Optimize button (perhaps a nice gradient or glowing effect to make it stand out).
  - Add styling for the AI response container to properly display the text and code blocks.

## Verification Plan

### Manual Verification
1. Run `python app.py`.
2. Open the browser, write some unoptimized C-like code (e.g., with unused variables).
3. Click the "🤖 AI Optimize" button.
4. Verify that the loading indicator appears.
5. Verify that the AI tab opens and populates with suggestions and optimized code.
