# AI Chess-Playing Robot (Minimax + Alpha–Beta)

This project implements a simple chess AI that plays against a human using:

- The `python-chess` library for rules and move generation
- The **Minimax** search algorithm
- **Alpha–Beta pruning** to speed up the search
- A basic **material-based evaluation function**

## Files

- `AI_Chess_Robot_Notebook.ipynb` – Jupyter notebook version with explanations and cells.
- `ai_chess_robot.py` – Standalone Python script you can run from the terminal.
- `AI_Chess_Robot_Presentation.pptx` – Slides for the CAP 4630 final project presentation.

## Requirements

- Python 3.x
- `python-chess` library

Install dependencies with:

```bash
pip install python-chess
```

## How to Run (Script)

```bash
python ai_chess_robot.py
```

Follow the prompts, choose your color, and enter moves as UCI (e2e4) or SAN (Nf3, O-O).

## How to Use the Notebook

1. Open `AI_Chess_Robot_Notebook.ipynb` in Jupyter or VS Code.
2. Run the cells to import dependencies and define functions.
3. Uncomment and run `play_game()` to play against the AI from the notebook.
