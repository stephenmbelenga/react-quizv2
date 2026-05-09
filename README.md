# React Quiz v2

A small React quiz application that presents timed multiple-choice questions and tracks the user's score. Built with Create React App and a simple JSON data source.

## Features

- Timed quiz with per-question timer
- Multiple-choice questions with immediate feedback
- Progress tracking and final score screen
- Lightweight, component-based React architecture

## Quick Start

Prerequisites: Node.js (>=14) and npm.

1. Install dependencies

```bash
npm install
```

2. Run the development server

```bash
npm start
```

Open http://localhost:3000 in your browser.

3. Build for production

```bash
npm run build
```

## Project Structure

- `public/` — static assets and HTML template
- `src/` — application source code
- `src/components/` — React components (App.js, Main.js, Question.js, Options.js, Timer.js, etc.)
- `data/questions.json` — quiz questions data

Key files:

- [src/components/App.js](src/components/App.js)
- [src/components/Main.js](src/components/Main.js)
- [src/components/Question.js](src/components/Question.js)
- [src/components/Options.js](src/components/Options.js)
- [data/questions.json](data/questions.json)

## Data Format

`data/questions.json` contains an array of question objects. Each object should include the question text, an array of options, and the index or id of the correct option. Example:

```json
[
  {
    "id": 1,
    "question": "Which language runs in a web browser?",
    "options": ["Java", "C", "Python", "JavaScript"],
    "correctIndex": 3
  }
]
```

## Customization

- To add questions, edit `data/questions.json`.
- To change timing, adjust the `Timer.js` component logic.

## Testing

No automated tests are included by default. You can add tests and run them with:

```bash
npm test
```

## Contribution

Feel free to open issues or submit pull requests to improve the quiz, add features, or fix bugs.

## License

This project is provided for learning and educational purposes only.
