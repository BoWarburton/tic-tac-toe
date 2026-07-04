# Copilot Instructions for Tic-Tac-Toe

## Running the Application

```bash
python main.py
```

This launches the Tkinter GUI window. No external dependencies are required beyond Python's standard library.

## Architecture

The application uses a **Model-View separation** pattern with two main classes:

- **`TicTacToeGame`** - Game logic layer that manages state independently of the UI
  - Tracks current board state in `_current_moves` (2D list of `Move` objects)
  - Maintains player rotation using `itertools.cycle`
  - Precomputes all valid winning combinations (rows, columns, diagonals) in `_get_winning_combos()`
  - Provides methods to validate moves, detect winners, and detect ties

- **`TicTacToeBoard`** - Tkinter GUI layer that presents the game to players
  - Uses `tk.Button` widgets in a grid layout, mapped to coordinates via `_cells` dict
  - Delegates game logic to the `TicTacToeGame` instance
  - Handles user input through the `play()` event handler
  - Updates UI state (button text, colors, display message) based on game state

**Key design principle**: Game logic is completely decoupled from the UI. The `TicTacToeGame` class knows nothing about Tkinter and could be reused with a different interface.

## Code Conventions

### Move Objects
Moves are represented as immutable `NamedTuple` objects with `row`, `col`, and `label` fields. Empty squares have `label=""`. This makes moves easy to track and compare for win detection.

### Win Detection
The `_get_winning_combos()` method leverages Python's `zip()` and list comprehensions to elegantly extract rows, columns, and diagonals once during board setup. Win checking compares sets of move labels along these precomputed paths.

### Player Management
Players cycle automatically using `itertools.cycle()` wrapped around the player tuple. This keeps the toggle logic simple: `self.current_player = next(self._players)`.

### Button-Coordinate Mapping
The `_cells` dictionary maps each button widget to its `(row, col)` coordinate. This mapping happens once during board creation and enables efficient lookup in the `play()` event handler.

## Testing

There are no automated tests in the repository. Testing is manual via the GUI.
