## 🧠 Overview

The `PeerManager` is a singleton class responsible for maintaining a list of connected peers, assigning local peer identity, and handling peer-related events (e.g., add/remove peer, check connection, fetch local peer info). It listens to event requests and executes associated commands for peer operations.

The peer object acts as the main identity token used across both game and chat communication logic. The `Peer` class encapsulates all details about a remote or local peer including:

* ID
* username
* IP address
* messaging port
* last active timestamp
* synchronization status

## ☕ Classes & Responsibilities

### `PeerManager`

* Singleton instance for global peer management.
* Ensures peers are added/removed safely.
* Provides local peer info and manages peer list.
* Responds to events like `ADD_PEER`, `GET_PEER_LIST`, `REMOVE_PEER`, etc.
* Contains internal security check to prevent unauthorized instantiation (non-main access).
* Handles event commands using the `ICommand` pattern.

#### 🧩 Commands:

* `ADD_PEER`, `CONNECTION_REQUESTED`: Adds new peer.
* `GET_PEER_LIST`: Returns array of currently connected peers.
* `GET_LOCAL_PEER`: Provides local peer instance.
* `IS_PEER_CONNECTED`: Checks if peer is connected.
* `REMOVE_PEER`: Removes peer by ID.

#### 🔄 Periodic Cleanup

Method `removeOldPeers()` removes any peer inactive longer than a configured threshold.

### `Peer`

* Represents a single chat participant.

#### 📌 Attributes:

* `peerId: String` – UUID string.
* `userName: String` – Display name for the UI layer.
* `ipAddress: InetAddress` – Network IP.
* `messagePort: int` – Port used for messaging.
* `lastCheckTime: Date` – Last time peer was active.
* `status: SynchronizationStatus` – Status used for game/chat synchronization.

## 🔁 Event-Based API

The manager listens for and reacts to event types (enum `EventType`) through `handleEvent(Event<?, ?> event)`.
This ensures loose coupling between the network, UI, and service layers.

✅ **Peer Lifecycle:**

* On `CONNECTION_REQUESTED`: Peer is added with status `PEER_REQUESTED_CONNECTION`.
* On timeout or disconnect: Peer removed from list.

---

## 📎 Example – Add Peer

```java
Peer newPeer = new Peer("abc-123", "JohnDoe", InetAddress.getByName("192.168.0.2"), 8080);
PeerManager.getInstance().addPeer(newPeer);
```

## 📎 Example – Get Local Peer Info

```java
Peer local = PeerManager.getInstance().getLocalPeer();
System.out.println(local.getUserName());
```

## 📎 Example – Event Dispatch

```java
GetConnectedPeerListEvent event = new GetConnectedPeerListEvent();
EventHandler.getInstance().sendEvent(event);
Peer[] peers = event.getOutput();
```

---

📁 **Relevant Files:**

* `PeerManager.java`
* `Peer.java`
* `EventHandler.java`
* `EventType.java`
* and more
---

