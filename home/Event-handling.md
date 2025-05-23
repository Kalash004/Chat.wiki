---
title: Event handling
---
## 🧠 Overview

The event-driven structure manages actions that affect both the UI and the Messaging API. It utilizes a queue system where all triggered events are processed in order, ensuring that the frontend (e.g., button clicks) remains decoupled from the backend logic (e.g., message delivery).

## ☕ Event Handler

### `EventHandler`

The `EventHandler` module handles events sent to it by various modules. Events are queued and processed one by one.

<pre><code class="language-java">
public class EventHandler implements Runnable {
    private boolean runFlag = true;
    private static EventHandler instance;
    private Queue<Event> events;
    private HashMap<EventReceiver, IListen> listeners;
    private EventHandler() {}

    public static EventHandler getInstance() {
        if (instance == null) {
            instance = new EventHandler();
            instance.events = new LinkedList<Event>();
            instance.listeners = new HashMap<EventReceiver, IListen>();
        }
        return instance;
    }

    public void run() {
        // TODO: run
        while (runFlag) {
            processEvent();
        }
    }

    public void putEvent(Event event) {
        events.add(event);
    }

    private void processEvent() {
        Event event = events.poll();
        if (event == null) {
            // TODO: handle exceptions
            // TODO: logger add log of exception
            return;
        }
        EventReceiver[] tempReceivers = event.getReceivers();
        for (EventReceiver receiver : tempReceivers) {
            if (!listeners.containsKey(receiver)) {
                // TODO: exceptions
                // TODO: logger add log of exception
                return;
            }
            // TODO: possible middle ware preprocessing add here
            IListen listener = listeners.get(receiver);
            listener.handleEvent(event);
        }
    }

    public void addListener(EventReceiver receiver, IListen listener)
    {
        this.listeners.put(receiver, listener);
    }
}
</code></pre>

### 📌 Responsibilities

- **Event Queue:** All triggered events are added to the queue.
- **Event Processing:** Events are processed sequentially by the event handler.
- **Listener Management:** Listens to various modules and delegates the events for handling.

### 🔄 Event Processing Flow

- Events are pulled from the queue.
- For each event, all relevant receivers are notified.
- Middleware processing can be added between event handling (optional).

## 📦 Example: `PublicMessageSendEvent`

This event is triggered when a user sends a public message via the UI.

```java
public class PublicMessageSendEvent extends Event {

    private EventSender sender;
    private EventReciever receiver;
    private final EventType type = EventType.PUBLIC_MESSAGE_SEND;

    private PublicMessageSendEvent() {}

    @Override
    public EventReciever getReciever() {
        return receiver;
    }

    @Override
    public EventSender getSender() {
        return sender;
    }

    @Override
    public EventType getType() {
        return type;
    }
}
````

### 📌 Event Components

* **Event Sender:** Defines the origin of the event (e.g., UI interaction).
* **Event Receiver:** Specifies the module responsible for processing the event (e.g., broadcasting the message).
* **Event Type:** Categorizes the event (e.g., `PUBLIC_MESSAGE_SEND`).

---

## 📎 Example – Event Dispatch

```java
GetConnectedPeerListEvent event = new GetConnectedPeerListEvent();
EventHandler.getInstance().sendEvent(event);
Peer[] peers = event.getOutput();
```

### 🗂️ Relevant Files

* `EventHandler.java`
* `Event.java`
* `EventSender.java`
* `EventReciever.java`
* `EventType.java`
