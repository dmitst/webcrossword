# WebCrossword - Monorepo

A suite of interactive web-based language learning applications featuring crossword puzzles and flashcards.

## 📦 Projects

This monorepo contains two independent applications:

### [Crossword Puzzle](./projects/crossword)
Interactive crossword puzzle generator and solver for language learning.
- **Location**: `projects/crossword`
- **Start**: `npm start` in the crossword directory
- **URL**: `http://localhost:8000/projects/crossword/dist`

### [Flashcards](./projects/flashcards)
Interactive flashcard application with vocabulary tracking.
- **Location**: `projects/flashcards`
- **Start**: `npm start` in the flashcards directory
- **URL**: `http://localhost:8000/projects/flashcards/dist`

## 📂 Structure

```
webcrossword/
├── projects/
│   ├── crossword/
│   │   ├── src/
│   │   ├── dist/
│   │   ├── package.json
│   │   └── README.md
│   ├── flashcards/
│   │   ├── src/
│   │   ├── dist/
│   │   ├── package.json
│   │   └── README.md
│   └── shared/
│       ├── data/          # Shared dictionary files
│       └── images/        # Shared UI icons
├── .gitignore
└── README.md
```

## 🚀 Quick Start

### Start Crossword
```bash
cd projects/crossword
npm start
# Visit http://localhost:8000/projects/crossword/dist
```

### Start Flashcards
```bash
cd projects/flashcards
npm start
# Visit http://localhost:8000/projects/flashcards/dist
```

## 📚 Shared Resources

Both projects share:
- **Dictionary Data**: Pre-loaded word lists in `/projects/shared/data`
  - Telc "Auf Jeden Fall" series (A1-A2)
  - Telc "Einfach Gut" series (A1-A2)
  - Custom dictionaries (A1, A2, B1, etc.)
- **Icons**: UI assets in `/projects/shared/images`

## 🎯 Features

### Crossword
- Automatic puzzle generation
- Interactive solving grid
- Hints and solutions
- Customizable grid size (10-20)
- Word reuse strategies
- Support for A1-B1 difficulty levels

### Flashcards
- Interactive card flipping
- Difficulty tracking (Easy/Hard/Forgotten)
- Face/Back side selection
- Progress monitoring
- Support for A1-B1 difficulty levels

## 🛠️ Technologies

- **Frontend**: Vanilla JavaScript (ES6+)
- **Styling**: CSS3
- **Icons**: SVG
- **Data**: Plain text files
- **Server**: Python HTTP server (for development)

## 📄 License

MIT

## 👥 Contributing

Contributions welcome! Please feel free to submit a Pull Request.

---

For project-specific details, see:
- [Crossword README](./projects/crossword/README.md)
- [Flashcards README](./projects/flashcards/README.md)
