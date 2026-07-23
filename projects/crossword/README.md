# Crossword Puzzle

Interactive crossword puzzle generator and solver for language learning.

## Features

- **Generate Puzzles**: Automatically generate crossword puzzles from word lists
- **Solve Puzzles**: Interactive grid for solving with helpful tools
- **Hints & Solutions**: Get hints or reveal answers
- **Customizable Grids**: Adjust grid size (10-20)
- **Word Reuse**: Control whether to reuse already used words
- **Difficulty Levels**: Support for A1-B1 German language levels
- **Custom Dictionaries**: Upload your own word lists

## Project Structure

```
crossword/
├── src/
│   ├── js/
│   │   ├── crossword.js           # Grid and puzzle logic
│   │   ├── crossword_generator.js # Puzzle generation engine
│   │   └── scripts.js             # UI and event handling
│   ├── css/
│   │   └── styles.css             # Styling
│   └── assets/
│       └── images/                # SVG icons and graphics
├── dist/
│   └── index.html                 # Entry point
├── package.json
└── README.md
```

## Getting Started

### Installation

```bash
cd projects/crossword
npm start
# or
python3 -m http.server 8000 --directory ../..
```

Open browser to: `http://localhost:8000/projects/crossword/dist`

### Usage

1. **Load Dictionary**: Select from pre-loaded dictionaries or upload custom words
2. **Configure**: Adjust grid size and word reuse strategy
3. **Generate**: Click the generate button to create a new puzzle
4. **Solve**: Click cells and type answers
5. **Help**: Use toolbar buttons for hints and solutions

## Dictionary Format

Plain text files with one word per line:
```
Wort
Phrase
another word
```

## Technologies

- Vanilla JavaScript (ES6+)
- CSS3
- SVG graphics

## License

MIT
