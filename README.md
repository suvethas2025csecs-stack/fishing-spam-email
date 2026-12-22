# Phishguard — Phishing Email Awareness Tool

A browser-only cybersecurity mini project built from the supplied requirements using HTML5, CSS3 and vanilla JavaScript. The design uses charcoal black, warm beige and cream with responsive layouts. No paid API, backend, framework, CDN, login or database is required.

## Run the project

1. Extract the ZIP.
2. Open the `phishguard-source` folder in VS Code.
3. Double-click `index.html` to open it in Chrome or Edge. Alternatively, open it using the VS Code Live Server extension.
4. Select Email Practice, Email Analyzer, Knowledge Quiz or My Results in the navigation.

No npm installation is necessary to run the application. The entire project works offline.

## Features

- Overview: warning sign cards, safe-response information, practice and quiz progress.
- Email Practice: six fictional training records; choose a classification and observed indicators; submit, review explanations and advance.
- Email Analyzer: sender, expected sender domain (optional), subject, body and unexpected attachment checkbox; five transparent rules; score label, explanations and a plain-text preview.
- Knowledge Quiz: five single-answer questions, feedback after submission and one credit per question.
- My Results: final quiz percentage, missed concepts, practice performance and confirmed restart.
- Responsive UI, native form controls, keyboard focus and informative status text.

## Project structure

```
phishguard-source/
  index.html
  css/
    style.css
  js/
    data.js
    app.js
  tests/
    logic-tests.cjs
    browser-tests.cjs
  README.md
  TEST-RESULTS.txt
```

### HTML

The HTML uses five page sections. Navigation links change the URL hash; JavaScript only shows the corresponding section. Native fieldsets and input elements support keyboard navigation.

### CSS

Theme variables are defined inside `:root` at the top of `css/style.css`. Change `--black`, `--cream`, `--paper`, and `--sand` to customize the palette. The styles use Flexbox, Grid, media queries and reduced-motion preferences.

### JavaScript

- `data.js`: six fictional scenario objects, five quiz questions, and warning indicators.
- `app.js`: DOM rendering, navigation, session state, input validation, rule scoring, answer submission, progress calculations and reset confirmation.
- `analyzeEmail(sample)`: returns an object with score, matched indicators and risk label.
- `submitPracticeAnswer()` and `submitQuizAnswer()`: guard against duplicate submissions.
- `showResults()`: calculates the final percentage only once all five questions have been answered and lists explanations.

## Training scoring rules

| Rule | Points |
| --- | ---: |
| Sender domain mismatch (if expected domain supplied) | 3 |
| Whole-word urgency term, ignoring case | 1 |
| Whole-word sensitive term, ignoring case | 3 |
| URL-like text in body | 1 |
| Marked unexpected attachment | 2 |

Each rule is counted once. The maximum score is 10. 0–2 = few visible indicators; 3–5 = review carefully; 6–10 = several warning indicators. These thresholds are educational heuristics, not validated detection metrics. A low score never proves an email is authentic or safe.

The practice section includes an additional manual unusual-offer indicator that is not part of automatic scoring.

## Safety and privacy

This is a defensive awareness exercise, not a phishing detector. All examples use fictional names and reserved `.example` domains, with inert links and attachment placeholders. Do not enter real inbox messages, credentials, verification codes or confidential data. Input is kept only in the active browser session, rendered using `textContent`, and never transmitted or persisted. Refreshing or restarting training resets the session. The app does not open links, access inboxes, send emails, scan files or load remote resources.

Awareness guidance used in the supplied requirements:
- CISA: https://www.cisa.gov/sites/default/files/2024-09/Secure-Our-World-Phishing-Tip-Sheet.pdf
- FTC: https://consumer.ftc.gov/articles/how-recognize-avoid-phishing-scams

## Testing

### Core logic checks (optional, requires Node.js)

```sh
node tests/logic-tests.cjs
```

15 dependency-free checks passed in the creation environment; see TEST-RESULTS.txt.

### Browser tests and screenshots (optional developer tooling)

These tests were prepared but could not be executed in the creation environment because its local browser binary was unavailable and browser file navigation was blocked. Run locally to validate navigation, forms, interactive state, clear/restart, keyboard and mobile width, and generate screenshots.

```sh
npm install --no-save playwright
npx playwright install chromium
node tests/browser-tests.cjs
```

The optional browser test command installs free developer testing tools only; the app itself is dependency-free. The browser test saves screenshots and overwrites TEST-RESULTS.txt with its browser test results. Run the core tests again if you want to regenerate the core test log instead.

For manual testing, complete all six practice records; try invalid and valid fictional analyzer input, load sample then Analyze, submit the quiz, review Results, cancel and confirm Restart training, and resize your browser to a phone width. Use Tab and Shift+Tab to inspect keyboard focus. Confirm no real link opens.

## Suggested demonstration

1. Open Overview and explain warning signs.
2. Complete a fictional practice exercise and discuss feedback.
3. Load a sample in Analyzer and explain each score contribution.
4. Submit the quiz and show My Results.
5. Explain why these simple rules cannot verify email authenticity.
