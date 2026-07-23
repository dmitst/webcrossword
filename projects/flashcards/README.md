# Flashcards

Interactive flashcard application for vocabulary and language learning with spaced repetition.

## Features

- **Flashcard Mode**: Study vocabulary with flip cards
- **Progress Tracking**: Mark cards as easy, hard, or forgotten
- **Face/Back Toggle**: Choose which side to study from
- **Difficulty Levels**: Support for A1-B1 German language levels
- **Custom Dictionaries**: Upload your own word/phrase pairs
- **Download Progress**: Export your studied cards

## Project Structure

```
flashcards/
├── src/
│   ├── js/
│   │   └── scripts.js             # UI, events, card management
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
cd projects/flashcards
npm start
# or
python3 -m http.server 8000 --directory ../..
```

Open browser to: `http://localhost:8000/projects/flashcards/dist`

### Usage

1. **Load Dictionary**: Select from pre-loaded dictionaries or upload custom cards
2. **Study**: 
   - View card front side
   - Click reverse button to flip to back
   - Mark difficulty: Easy, Hard, or Forgotten
3. **Track Progress**: Monitor cards studied in header
4. **Face/Back**: Choose which side appears first

## Dictionary Format

Plain text files with one term per line (can include phrase pairs):
```
Wort
Phrase
another word
```

## Card Difficulty

- **Easy** ✓: Word you know well
- **Hard** ✗: Word is difficult, needs review  
- **Forgotten** 🔄: Start this card over from the beginning

## Technologies

- Vanilla JavaScript (ES6+)
- CSS3
- SVG graphics

## License

MIT
