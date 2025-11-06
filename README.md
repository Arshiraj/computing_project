Tic Tac Toe Game (C++)

A simple console-based Tic Tac Toe game built using C++.
This project demonstrates basic game logic, player input handling, board management, and win/tie detection using clean, modular C++ code.

📌 Features

Two-player mode (X vs O)

3x3 board printed in the console

Input validation for correct positions (1–9)

Auto check for:

Row wins

Column wins

Diagonal wins

Tie condition

Uses C++ STL (vector, algorithm)

Beginner-friendly and well-structured

🛠 Technologies Used

C++

STL (vector, algorithm)

Console-based UI

🚀 How to Run the Project
1. Clone this Repository
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

2. Compile using g++
g++ tic_tac_toe.cpp -o tic_tac_toe

3. Run the Game
./tic_tac_toe

🕹 Game Rules

The board has 9 positions: 1 to 9

Player X always starts first

Players select a position that is not already occupied

Win conditions:

3 in a row

3 in a column

3 in a diagonal

If all 9 positions are filled without a winner → Tie

📄 Code Structure
Function	Description
printBoard()	Displays the current game board
takeTurn(string player)	Handles player input and updates the board
checkGameOver()	Detects win or tie
main()	Main game loop, switching players
✅ Sample Output
- | - | -
- | - | -
- | - | -

X's turn.
Choose a position from 1-9: 5

- | - | -
- | X | -
- | - | -

O's turn.
Choose a position from 1-9:

📌 Future Enhancements

Add single-player mode using AI (Minimax)

Add replay/restart option

Add colored output for better UI

Add score tracking system

Convert to GUI (SFML, SDL, Qt)
