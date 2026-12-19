# Thermal Search

Thermal Search is a small German-language search and rescue game. Find the survivor hidden in one of 16 heat-sensor cells, either by searching manually or by exploring Grover's quantum search algorithm. The browser game uses a turn-based comparison between a human player and a simulated Grover player.

## Requirements

- Python 3.10 or newer
- pip

The quantum mode uses Qiskit and Qiskit Aer. Dependencies are listed in `requirements.txt`.

## Run the web game

From the project root, create and activate a virtual environment, install dependencies, then start Flask:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python src/app.py
```

On Windows, activate the environment with `.venv\Scripts\activate`. Open [http://127.0.0.1:8080](http://127.0.0.1:8080) in a browser. The start screen lets you choose the classic or quantum mode and includes an in-game guide.

The game state is saved locally in a `gamestate.json` file. The server currently runs in Flask debug mode and is intended for local use.

## Console versions

There are also command-line entry points:

```bash
python src/main.py          # manual search menu
python src/main_grover.py   # Grover search
python src/main_human.py    # human game
```

## How it works

- A new 16-cell grid is generated with one hidden survivor and heat readings for each cell.
- In classic mode, the player chooses cells to scan.
- In quantum mode, the game builds a Qiskit circuit in an equal superposition, applies a phase oracle and amplitude amplification, then samples a measurement using Qiskit Aer.
- The browser interface is served from `public/`; the Flask API and game logic are in `src/`.

## Project layout

```text
public/                 Browser UI, styles, and JavaScript
src/app.py              Flask application and game API
src/player/             Human and Grover player implementations
src/grid.py             Search grid and heat readings
src/game_manager.py     Turn and round management
requirements.txt        Python dependencies
```
