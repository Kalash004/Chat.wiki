---
title: Program structure
---













<H1>Program Structure</H1>
<H3>1. How do program components work with each other?</H3>
![CP2_pjv](uploads/e5a5121c6351c82c2867209862ef5aaa/CP2_pjv.png)

<details>
<summary><strong>❓ Notes (first diagram)</strong></summary>
<ul>
  <li><strong>Event handler</strong> - Accepts events, adds them to a queue, passes them thru middleware, sends them to the specific component.</li>
  <li><strong>ApiController</strong> - Controls MessageServer/Client, DiscoveryServer/Client.
  <li><strong>Watchdog</strong> - Used as a timer, sends specific events that depend on time. Able to stop program if something wrong occurs.</li>
  <li><strong>UI</strong> - JavaFx</li>
  <li><strong>Middleware</strong> - Parses events. Will be used for minigames where logical operations and calculations are processed
</ul>
</details>
<H3>2. Complete class & method diagram</H3>
![p2pdiagram](uploads/0c946c1c1b617371e988e21dce23338a/image.png)<details>
<summary><strong>❓ Notes (second diagram)</strong></summary>

<ul> 
  <li>Program is launched in the <em>Application</em> file.</li>  
  <li><em>Event</em> is the parent of all the specific events (more will be added: private message sending, disconnection, tictactoe playing request, tictactoe move etc.).</li>
  <li><em>MainOptionsController</em> is the parent of all FXML controllers and handles settings that change the whole frontend (looks of the visual interface - dark mode, different fonts etc.).</li>
</ul>

</details>

