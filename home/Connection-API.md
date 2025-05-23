---
title: Connection API
---


## 🧠 Overview

The `Connection API` is responsible for discovering clients, tracking their status, disconnecting users, and handling client communication.

## ☕ Discovery API

### `DiscoveryClient`

The `DiscoveryClient` sends a UDP broadcast discovery message with the message type `hello`.

### `DiscoveryServer`

The `DiscoveryServer` listens for incoming discovery requests. Upon receiving a `hello`, it responds using the `Sender` module with a `conack` message.

### 📌 Message Types

- **`HELLO`:** Sent by clients to announce their presence.
- - **`CONNECTION_REQUEST`:** Sent by a newly connected client to all connected peers to get `CONNECTION_ACKNOWLEDGEMENT`.
- **`CONNECTION_ACKNOWLEDGEMENT`:** Confirmation message sent back by the server.
- **`MESSAGE_PRIVATE`:** Sends a given 1-to-1 message to a selected peer.
- **`MESSAGE_PUBLIC`:** Sends a given public message to all connected peers.
- **`BYE`:** Sent by clients when their application is closed. Needed to remove the client from other's peer lists.  
- **`TIC_TAC_TOE_INVITE`:** Sends an invite to a TicTacToe game to a selected peer.
- **`TIC_TAC_TOE_STATUS`:** Sends a TicTacToe game status update (current state of the board) to a selected peer.
---

## 📖 Reader & Sender

### Reader part

- The `Reader` is used for receiving other clients' messages.
- It consists of `MessageServer` file which controls `ClientServer` instances that are created for each connected peer.
- `ClientServer` handles receiving all message types and sends them to other parts of the application (such as UI to show the message and message history to store it).

### Sender part

- The `Sender` is used for sending messages to other clients.
- `MessageClient` file is responsible for sending a given message type to all or one specific user.

---


## 📡 Used Protocols

- **UDP:** Used for discovering the client. It handles message types like `HELLO`, `CONNECTION_ACKNOWLEDGEMENT`, `CONNECTION_REQUEST`.
- **TCP:** Used for communication between clients. It handles message types like `SYNCHRONIZATION`, `MESSAGE_PUBLIC`, and `MESSAGE_PRIVATE`.
