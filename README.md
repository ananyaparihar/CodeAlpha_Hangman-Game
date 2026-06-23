# Hangman Game

A classic, interactive, text-based Hangman game built using Python. Players guess a randomly chosen computer-related word, one letter at a time, within a maximum of 6 incorrect attempts. The game features full input validation, visual ASCII hangman stages, and live statistics tracking.

## Objective
The objective of this project is to build a fun, beginner-friendly terminal game that demonstrates core programming concepts like control flow, loops, standard library utilization, list/string manipulations, and function scoping in Python.

## Features
*   **Predefined Word List**: Selects from a list of standard tech words (`python`, `computer`, `developer`, `coding`, `project`).
*   **ASCII Stages**: Renders beautiful ASCII graphics of the gallows and hangman progressing with each incorrect guess.
*   **Guessed Letter Tracking**: Tracks all guessed letters (both correct and incorrect) to prevent duplicate guesses and show history.
*   **Robust Input Validation**: Rejects empty inputs, multi-character strings, numbers, and symbols with clear error explanations.
*   **Game Statistics**: Tracks total games played, wins, losses, and win rate across the entire terminal session.
*   **Interactive Play Again Option**: Prompts the user to start a new game immediately after a win or loss without exiting the script.

## Concepts Used
*   **Randomization**: The `random.choice()` function is used to pick a word from the list.
*   **Loops**: 
    *   Outer `while` loop controls the session, prompting for new games.
    *   Inner `while` loop drives individual guess rounds.
    *   Validation `while` loops ensure players enter correct input formats.
    *   `for` loops traverse letters for displaying placeholders.
*   **Conditionals**: `if-elif-else` branches manage input checks and win/loss states.
*   **Data Structures**:
    *   `lists` are used to store the word bank, the guess history, and the ASCII stages.
    *   `dicts` are used to maintain session-wide statistics.
    *   `strings` are used for printing feedback, joining letters, and text comparisons.
*   **Functions**: Modular code organization using helper functions:
    *   `choose_word()`
    *   `display_word()`
    *   `get_valid_guess()`
    *   `play_game()`
    *   `play_again()`
    *   `main()`

## Suggested GitHub Project Structure
Here is the recommended folder structure for hosting this repository on GitHub:

```text
Hangman-Game/
│
├── .gitignore               # Excludes python cache files (__pycache__/)
├── README.md                # Project documentation (this file)
├── hangman.py               # Game source code
└── screenshots/             # Screenshots of gameplay for GitHub preview
    ├── game_start.png       # Starting state of the game
    ├── win.png              # Winning screen representation
    └── lose.png             # Game over / gallows full stage screen
```

## How to Run the Project

1.  **Clone this repository** or copy the files into a local folder:
    ```bash
    git clone https://github.com/your-username/Hangman-Game.git
    cd Hangman-Game
    ```
2.  **Run the script**:
    Launch the game directly from your terminal using Python:
    ```bash
    python hangman.py
    ```

---

## Sample Gameplay

### Game Start
```text
=============================================
             WELCOME TO HANGMAN
=============================================

=============================================
                GAME STARTED!
=============================================

       +---+
       |   |
           |
           |
           |
           |
    =========
    
Word to guess: _ _ _ _ _ _
Remaining attempts: 6
Guessed letters: None
---------------------------------------------
Guess a letter: p
```

### Guess Validation (Errors)
```text
Guess a letter: 5
Error: Invalid character. Please enter an alphabetic letter (A-Z).
Guess a letter: hello
Error: Please enter only one letter at a time.
Guess a letter: 
Error: Input cannot be empty. Please enter a letter.
```

### Win Screen
```text
       +---+
       |   |
       O   |
      /|   |
           |
           |
    =========
    
🎉 CONGRATULATIONS! YOU WON! 🎉
You guessed the word: PYTHON
*********************************************

--- SESSION STATISTICS ---
Total Games Played: 1
Wins: 1
Losses: 0
Win Rate: 100.0%
--------------------------
```

---

## Technical Analysis

### 1. Program Flow Step-by-Step
1.  **Initialization**: The script starts by initializing the session stats dict `{"total": 0, "wins": 0, "losses": 0}`.
2.  **Word Selection**: The script calls `choose_word()`, which uses `random.choice()` to pick a target word.
3.  **Round Set-up**: Resets guesses and sets attempts remaining to 6.
4.  **Turn Loop**:
    *   Prints the current state (ASCII stage, guessed letters, and underscores).
    *   Calls `get_valid_guess()`, which runs validation loops until a single, un-guessed letter is input.
    *   Checks if the letter exists in the target word. If yes, it reveals it. If no, it increments incorrect guesses (progressing the gallows ASCII art).
    *   Checks if the word is fully guessed (Win) or if attempts run out (Loss).
5.  **Clean up**: Updates stats, prints stats, and calls `play_again()` to determine whether to repeat from Step 2.

### 2. Complexity Analysis
*   **Time Complexity**:
    *   *Word Selection*: $O(1)$ since selecting from a fixed list of 5 words is instantaneous.
    *   *Input Validation*: $O(G)$ where $G$ is the number of letters guessed so far (checking `guess in guessed_letters` runs in linear time relative to guessed list size).
    *   *Word Display*: $O(W)$ where $W$ is the length of the secret word (typically $6$-$9$ characters).
    *   *Overall Game Loop*: $O(M \times W)$ where $M$ is the maximum number of incorrect guesses plus correct guesses (bounded by $\approx 26$ alphabet iterations). Since $W$ is tiny, the game runs in $O(1)$ effectively, taking sub-millisecond execution times.
*   **Space Complexity**: 
    *   $O(1)$ auxiliary space. The variables stored in memory (lists of guessed letters, target word, stats dictionary) are small and bounded by the English alphabet size ($26$ characters), requiring negligible memory.

### 3. Future Improvements
1.  **Dynamic Word Lists**: Load words from a larger local file or fetch them from an external API (like a random word generator).
2.  **Categories and Difficulty**: Let players choose categories (e.g., Tech, Animals, Countries) or difficulty levels (shorter/longer words, fewer attempts).
3.  **Graphical Interface**: Transition the console game into a graphical environment using libraries like `tkinter` or `pygame`.
