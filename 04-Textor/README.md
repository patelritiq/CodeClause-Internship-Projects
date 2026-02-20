# Textor ✍️
## A Basic Text Editor with Spell Checking

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)
[![Tkinter](https://img.shields.io/badge/Tkinter-GUI-orange.svg)](https://docs.python.org/3/library/tkinter.html)
[![NLTK](https://img.shields.io/badge/NLTK-NLP-green.svg)](https://www.nltk.org/)

A lightweight text editor with real-time spell checking using NLTK's 236,000-word English corpus. Features instant visual feedback, file operations, and word count tracking.

---

## Project Overview 📊 

Textor is a desktop text editor that validates spelling as you type, highlighting misspelled words in red. Built with Tkinter for GUI and NLTK for dictionary-based validation, it provides a distraction-free writing environment with immediate feedback.

### Features
- Real-time spell checking with visual highlighting
- File operations (New, Open, Save)
- Live word count in status bar
- Dictionary-based validation (~236K words)
- Regex-powered text processing

---

## Quick Start 🚀 

### Prerequisites
- Python 3.9+
- NLTK words corpus

### Installation

1. **Navigate to project directory:**
   ```bash
   cd 04-Textor
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Generate dictionary (if words.txt missing):**
   ```python
   import nltk
   nltk.download('words')
   from nltk.corpus import words
   
   with open("words.txt", "w") as file:
       for word in words.words():
           file.write(word + "\n")
   ```

4. **Run the application:**
   ```bash
   python textor.py
   ```

---

## Use Cases 🎯 

- Quick note-taking with instant spell feedback
- Draft writing for students and writers
- Lightweight alternative to resource-heavy editors
- Learning tool for text processing and GUI development

---

## License 📄 

MIT License

---

## Author 👨‍💻 

**Ritik Pratap Singh Patel**  
Former Python Development Intern @ Sudaku CodeClause  
**Completion Date**: June 8, 2024

---

*Write better, one word at a time.* ✍️✨
