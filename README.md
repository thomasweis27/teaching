# Teaching: Python, Algorithms and Machine Learning Lessons

Lessons and projects from the hundreds of private and group programming lessons I've taught since summer 2022.
Each lesson is a single runnable Python file: the numbered files build on each other, and the projects put each topic into practice.
Most of my lessons run on [Replit](https://replit.com/@thomasweis27?tab=repls), where many more live.

## How I use this

1. **Beginners** work through [Python Classes](Python%20Classes) in order: one concept lesson (`x.0`), then a project or two that uses it.
2. **Then students choose a direction:**
   - games and graphics with [Pygame](Pygame) or [Tkinter](Python%20Classes/Tkinter)
   - math challenges on [Project Euler](https://projecteuler.net/)
   - general problem-solving on [Codewars](https://www.codewars.com/)
3. **Advanced students** move on to [Algorithms](Algorithms) and [Machine Learning & AI](Machine%20Learning%20%26%20AI).

## Curriculum

### Python Classes

| # | Lesson | Concepts | Projects |
| --- | --- | --- | --- |
| 1 | Printing, Inputs, if, elif & else | `print`, `input`, conditionals | Choose-Your-Own-Adventure |
| 2 | For & While Loops | loops, counters, input validation | ATM |
| 3 | Lists and Arrays | lists, arrays, `random` | Rock, Paper, Scissors · Matplotlib & NumPy |
| 4 | Indexing | indexes, slicing, strings | Caesar Cipher · Alphabetical Order · Tic-Tac-Toe · Connect Four · Hangman · Battleship |
| 5 | Functions | parameters, return values, built-ins | ATM with Functions · Password Checker |
| 6 | Dictionaries | key–value data | Pet Shop |
| 7 | Classes | objects, methods, attributes | Adding Methods & Attributes · Personal Classes |

**Extras:** [Computer Science Concepts](Python%20Classes/Computer%20Science%20Concepts) (binary, ASCII),
[Pull from Files](Python%20Classes/Pull%20from%20Files) (reading web pages and writing text files),
[Tkinter](Python%20Classes/Tkinter) (GUIs, including a Snake game) and
[Miscellaneous](Python%20Classes/Miscellaneous) (timing code, `match`/`case`, batch file renaming).

### Algorithms

| # | Topic |
| --- | --- |
| 1.0 | Sorting and searching overview |
| 1.1–1.6 | Bubble, selection, insertion, merge, quick and heap sort |

Sample data and a timing helper are in [Algorithms/Resources](Algorithms/Resources), so students can race the sorts against each other.

### Machine Learning & AI

| # | Topic |
| --- | --- |
| 1.0 | Machine learning terms |
| 1.1 | Teachable Machine: Rock, Paper, Scissors |
| 1.2 | MNIST data and ML concepts |
| 2.0 | Types of machine learning models |
| Project | Fake News Detector |

### Pygame and Cybersecurity

- [Pygame](Pygame): an introduction to game loops, drawing and events.
- [Cybersecurity](Cybersecurity/Topics.md): core concepts such as the CIA triad.

## Running the lessons

Each file runs on its own with Python 3.10 or newer (`match`/`case` needs 3.10):

```bash
python3 "Python Classes/2.1 ATM Project.py"
```

A few lessons need extra packages: `pip install matplotlib numpy pygame googlesearch-python`.
Some files contain intentional blanks marked as challenges for the student to fill in.

## Credits and privacy

Many of these files were written live during lessons together with students under 18; personal information has been removed.
Lessons based on iD Tech curriculum, and code adapted from websites, are credited at the top of the file.
