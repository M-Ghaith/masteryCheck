# MasteryCheck — A browser-based JavaScript knowledge quiz

## Features

- Multiple-choice exam with navigation between questions (Previous / Next)
- No feedback during the exam — results and explanations revealed only at the end
- Per-question score breakdown with correct/incorrect highlighting and rationale
- Zero dependencies — runs directly in any browser, no build step required

## Tech Stack

- **HTML5** — single-file app (`index.html`)
- **Vanilla JavaScript** — quiz engine, state management, DOM rendering
- **CSS3** — custom properties, responsive card layout

## Quick Start

```bash
# Clone the repo
git clone https://github.com/m-ghaith/masterycheck.git
cd masterycheck

# Open in browser (no server needed)
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows
```

To add or change questions, edit the `quizData` object at the top of the `<script>` block in `index.html`.

## Future Improvements

- [ ] Support loading questions from an external JSON file or API
- [ ] Add a timer per question or for the full exam
- [ ] Persist progress in `localStorage` so the exam survives a page refresh
