---
title: User Manual
---


# :satellite: Running the Application

<details>
<summary>

**:rocket: Starting the App**

</summary>

- Open the `peer-to-peer-chat` project in **IntelliJ IDEA**.
- Navigate to the `_main` folder and run the `Application` class to start the app.

</details>

---

# :technologist: Main Menu & Connecting to the Network

<details>
<summary>

**:closed_lock_with_key: Login & Connect**

</summary>

![image](uploads/9df8b77c132baa403d16c589268d085d/image.png){width="385" height="246"}

- Enter your **username** in the input field.
- Username must be **3-20** characters long and can only contain:
  * _Letters: a–z, A–Z_
  * _Digits: 0–9_
  * _Underscore: \__
  * _Dot: . (not at the start or end)_
  * _Hyphen: - (not at the start or end)_
- Click on the **"Connect"** or press `ENTER` to join the network.
- Once connected, you'll enter the **Public Chat** window.

</details>

---

# :speech_balloon: Messaging

<details>
<summary>

**:earth_africa: Public Messaging**

</summary>

![image](uploads/e03fc540a124e76a25b7dcfe300d0e0d/image.png){width="597" height="402"}

- Messages sent here are visible to **all connected users** — even those who connect **after** the message was sent.
- :clock4: Each message shows the **sender's name** and a **timestamp** (HH:MM:SS).
- :white_check_mark: The label above the chat indicates chat status: either `"No connected users"` or `"Public chat"` if users are online.
- :scroll: The right panel shows message history. The left panel lists online users. Click on a user to start a **private chat**.
- :exclamation: If a user disconnects, their public messages will remain in the message history. History is preserved until all users disconnect.

</details>

<details>
<summary>

**:lock: Private / 1-on-1 Messaging**

</summary>

![image](uploads/1e13f7d0cd9e9f1fac3ec7bd8dbcdb71/image.png){width="597" height="402"}

- Communicate privately with a selected user.
- :white_check_mark: Chat history is preserved as long as both users remain connected.
- :repeat: Use the **"Switch to public chat"** button to return to the global chat.
- :x: If a user disconnects, the private chat and its history are permanently erased. If you're in a private chat at the time, you'll be redirected back to the public chat window.

</details>

<details>
<summary>

**:incoming_envelope: Sending Messages**

</summary>

- Type your message into the bottom-right text field and click on **"Send"** or press `ENTER`.
- :exclamation: A message cannot be empty (e.g. only spaces or newlines are not allowed).
- Works identically in both public and private chat windows.

</details>

---

# :video_game: TicTacToe

<details>
<summary>

**:joystick: Starting a Game / Game Invitations**

</summary>

- In a **private chat**, click the **"Play TicTacToe"** button to send an invite.
- An automatic invite message is sent to the selected user.
- After sending an invite, you cannot invite others or accept new invites.
- :white_check_mark: If you receive an invite and haven’t sent one yourself, you can start the game by clicking **"Play TicTacToe"** while in private chat with the sender.

</details>

<details>
<summary>

**:game_die: Playing the Game / Gameplay Info**

</summary>

![image](uploads/032ce66c152e858ac2ceaee685a52841/image.png){width="597" height="391"}

- The player who sent the invite plays **first** as **'X'**.
- The player who accepted the invite plays as **'O'**.
- A **status label** shows whose turn it is and the current game state (your turn, opponent's turn, win, loss).
- :x: If a player disconnects, the game ends automatically and you return to public chat.

:blue_book: Game rules can be found [here](https://en.wikipedia.org/wiki/Tic-tac-toe).

</details>

---

# :gear: Options

<details>
<summary>

**:puzzle_piece: List Of Settings**

</summary>

![image](uploads/98ac55247a140145383fed0bb1b0d494/image.png){width="398" height="400"}

- Toggle **Dark Mode** on/off (enabled by default).
- Change sorting in the **user list**:
  - Alphabetical A–Z _(default)_
  - Alphabetical Z–A
  - By most recent message in (sender, who sent a private message to you most recently, appears at the top, new users appear at the bottom)
  - Sorting is applied dynamically as users or messages are updated.

</details>

