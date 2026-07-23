# WebCrossword

An interactive web-based crossword puzzle and flashcard application for language learning.

## Features

- **Crossword Puzzles**: Generate and solve crossword puzzles from custom word lists
- **Flashcards**: Practice with interactive flashcard mode
- **Difficulty Levels**: Support for A1-B1 German language levels
- **Custom Dictionaries**: Upload your own word lists
- **Progress Tracking**: Mark cards as easy, hard, or forgotten

## Project Structure

```
webcrossword/
├── src/
│   ├── js/              # JavaScript source files
│   ├── css/             # Stylesheets
│   ├── assets/
│   │   └── images/      # SVG icons and graphics
│   └── data/            # Dictionary and data files
├── dist/                # Distribution (entry point: index.html)
├── package.json         # Project metadata and scripts
└── README.md           # This file
```

## Getting Started

### Prerequisites

- Modern web browser (Chrome, Firefox, Safari, Edge)
- Python 3 (for local server)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/dmitst/webcrossword.git
cd webcrossword
```

2. Start a local development server:
```bash
npm start
# or
python3 -m http.server 8000 --directory .
```

3. Open your browser and navigate to: `http://localhost:8000/dist`

## Usage

### Crossword Mode
- Select or upload a dictionary
- Adjust grid size (10-20)
- Choose word reuse strategy
- Click on cells to fill in answers
- Use toolbar buttons for hints and solutions

### Flashcard Mode
- Load a dictionary
- View cards and flip to see answers
- Mark cards as easy/hard/forgotten
- Track your progress

### Dictionary Management
- **Pre-loaded Dictionaries**: Telc "Auf Jeden Fall" and "Einfach Gut" series
- **Custom Upload**: Upload your own .txt files with words/phrases
- **Download**: Export your current dictionary

## File Format

Dictionary files should be plain text files (.txt) with one word or phrase per line:
```
Wort
Phrase
another word
```

## Technologies

- **Frontend**: Vanilla JavaScript (ES6+)
- **Styling**: CSS3
- **Icons**: SVG
- **Data Format**: Plain text

## License

MIT

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
