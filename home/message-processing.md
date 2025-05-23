---
title: Message managing
---
### 🧠 Overview

* `MessageServiceController` component manages message history, both public and private, between peers using event-driven logic.

### 🗃️ Public Message Handling

* Uses a `HashMap<Peer, ArrayList<Message>>` to store public messages, where each peer key contains all messages sent by them.
* Automatically creates a message list if one does not exist for a peer.
* Filters duplicate messages using `messageId`.

### 🔒 Private Message Handling

* Uses a `HashMap<Peer, ArrayList<Pair<Peer, Message>>>` for storing private messages.
* Supports message pairing with recipient peers.

### 🧩 Command Registration (EventType Handling)

* `ADD_MESSAGE_TO_HISTORY` → handled by `CommandAddMessage`
* `ADD_PRIVATE_MESSAGE_TO_HISTORY` → handled by `CommandAddPrivateMessage`
* `GET_MESSAGE_HISTORY` → handled by `CommandGetMessageHistory`
* `GET_PRIVATE_MESSAGE_HISTORY` → inline handler returning messages for a specific peer
* `ADD_MORE_MESSAGES` → inline handler for batch message addition

### 📋 Selected Methods

* `addMessage(peer, message)` – Adds a new public message.
* `getPeerPrivateMessage(peer)` – Fetches private messages for a given peer.
* `removePrivatePeerMessages(peer)` – Deletes all private messages for a peer.
