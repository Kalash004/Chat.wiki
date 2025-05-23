---
title: Minigames - TicTacToe
---
## 🎮 Minigame Integration – TicTacToe

<em>Our P2P chat application includes a built-in minigame: <a href="https://en.wikipedia.org/wiki/Tic-tac-toe" target="_blank">TicTacToe</a>.
More simple minigames may be added in the future.</em>

### 🖼️ Frontend – FXML Controller

![image](){width=159 height=98}

* Implemented in the `TicTacToeController` file.
* Rendered as a 3×3 grid of `Button` elements using FXML (design of the buttons is yet to be improved)
* Each button has 3 possible states: **empty**, **'X'**, or **'O'**.
* Clicking an empty field triggers an event handled by the `TicTacToeController`, which sends the action to the middleware.

### 🔧 Middleware – Game Logic

* Implemented in the `TicTacToeGameHandler` and `TicTacToeGame` classes.
* `TicTacToeGameHandler` is instantiated in `TicTacToeController` when starting a new game and is responsible for:

  * Communication with the UI layer
  * Communication with the API layer - sending/receiving board from the other player (event handling)
  * Game status tracking
* `TicTacToeGame` processes the current board state and determines:

  * Valid moves
  * Player turn switching
  * Win/loss/draw detection

### 📨 Backend – Message Handling

* Receives messages from the remote peer (client A → client B).
* Passes the message to client B's game handler middleware to update their game board and UI.
* This ensures game synchronization between both players in real time.
