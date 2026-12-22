Pygame Chess

A two-player chess game made with Python and Pygame. Runs on a 75×75 pixel grid with move validation, captured-piece tracking, check highlighting, and a restart option on game over.

Features
- Movement rules for each piece (including pawn blocking and 2-square opening moves)
- Turn switching and selection reset on misclicks
- Sidebar showing captured white and black pieces
- Flashing check box around the king
- Game-over screen with restart

Files
- `main.py` — Main game loop, rendering, and chess logic
- `requirements.txt` — Dependencies
- `assests/` — Piece sprites

How to Run
```bash
git clone [https://github.com/debasmita-saha-2108/pygame-chess.git](https://github.com/debasmita-saha-2108/pygame-chess.git)
cd pygame-chess
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
python main.py
