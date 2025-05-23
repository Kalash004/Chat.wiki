---
title: Coroutine
---
# :gear: Overview

The `CoroutineService` is responsible for managing background asynchronous tasks ("coroutines") in a thread-safe and event-driven manner. It supports the lifecycle of these coroutines — from adding and resuming, to stopping them gracefully based on application-level events.

---

## :thread: Coroutine Management

### :dna: `CoroutineService`

- Singleton service responsible for executing and managing all registered coroutines.
- Runs in a separate thread to ensure coroutines execute asynchronously without blocking the main application.
- Uses a `ConcurrentLinkedQueue` for thread-safe queuing of coroutine tasks.

---

## :puzzle_piece: Core Responsibilities

- **Queue Management:** Maintains a queue of `ICorutine` instances which represent resumable async tasks.
- **Execution Loop:** Continuously pulls from the coroutine queue, resumes them, and re-queues them if they are still running.
- **Lifecycle Control:** Provides methods to start or stop the service thread.
- **Event Reaction:** Listens for application-level events (like `PROGRAM_START`, `PROGRAM_END`) and runs pre-registered commands in response.

---

## :brain: Coroutine Execution Flow

### :arrow_forward: `start()`

- Starts the coroutine thread if not already running.
- Sets `runFlag = true`, allowing the execution loop to operate.

### :repeat: `run()`

- Runs an infinite loop (as long as `runFlag` is true).
- Every 50ms, checks the coroutine queue:
  - Dequeues a coroutine.
  - Calls `resume()` on it.
  - If still active, adds it back to the queue.
- Automatically skips infinite coroutines when the service is stopping.

### :stop_button: `stop()`

- Gracefully halts execution:
  - Signals the loop to stop via `runFlag = false`.
  - Waits for the thread to join (complete).
  - Cleans up internal thread reference.

---

## :incoming_envelope: Event-Driven Behavior

### :bell: Event Listener

Implements the `IListen` interface and reacts to events by triggering commands:

### :pushpin: Pre-registered Events

| EventType | Command Description |
|-----------|---------------------|
| `PROGRAM_START` | Triggers `CommandStartWatchdog` |
| `PROGRAM_END` | Logs shutdown, invokes `stop()` |

---

## :brick: Internal Components

- **`ICorutine`** – Interface for any resumable task.
- **`ICommand`** – Interface used to encapsulate logic triggered by system events.
- **`EventHandler`** – Central hub that dispatches `Event` objects to listeners.

---

## :pushpin: Notes

- Thread-safe and non-blocking, ensuring smooth application behavior.
- All lifecycle changes are logged via SLF4J (`Logger`).
- Service respects shutdown by cleaning up infinite coroutine loops.
- Coroutine have a special tag (INFINITE or FINISHABLE) it lets the system know if the coroutine might run indefinetly or will eventually stop. This is needed to handle program end. If the coroutine is infinite and the end event was handled, this coroutine is automatically stopped.