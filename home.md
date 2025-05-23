---
title: Peer-to-peer chat
---























<H1>What is P2P?</H1>
<em><strong>Peer-to-peer (P2P)</strong> chat is a communication method that allows users to send messages directly to one another without relying on a central server. 
This allows for decentralized communication, greater user privacy, and no central point of failure.</em>

<H1> Wiki Branches </H1>
<H3> Technical documentation </H3>
<ul>
 <H5> Structure & principles </H5>
  <li><a href="home/Class-structure---diagram">Program structure</a></li>
  <li><a href="home/Event-handling">Event handling</a></li>
  <H5> Services & layers </H5>
   <li><a href="home/Connection-API">Connection API</a></li>
  <li><a href="home/coroutine">Coroutine</a></li>
  <li><a href="home/peer-managing">Peer managing</a></li>
  <li><a href="home/message-processing">Message managing</a></li>
  <li><a href="home/Frontend---FXML">Frontend - FXML</a></li>
  <H5> Games </H5>
  <li><a href="home/Minigames---TicTacToe">Minigames - TicTacToe</a></li>

</ul>
<H3> User documentation </H3>
<ul>
 
  <li><a href="home/user-manual">User manual</a></li>
  <li><a href="home/faq">Q&A</a></li>
  
</ul>
<H2>Use cases</H2>
<ul> 
  <li>Decentralized communication</li>  
  <li>Privacy-focused messaging</li>
  <li>Local network chatting (no internet required)</li>
</ul>

<H1>Architecture & How It Works</H1>

<details>
<summary><strong>1. Peer Discovery</strong></summary>
<ul>
  <li>Peers can broadcast their presence via UDP.</li>
  <li>Peers can connect via IP address after the discovery phase.</li>
</ul>
</details>

<details>
<summary><strong>2. Connection Setup</strong></summary>
<ul>
  <li>Once discovered, peers establish a direct connection using TCP sockets.</li>
  <li> NAT is not supported.</li>
</ul>
</details>

<details>
<summary><strong>3. Messaging</strong></summary>
<ul>
  <li>Messages are sent directly from one peer to another using JSON protocol.</li>
  <li>Each message include metadata such as sender ID, timestamp, and encryption info (if implemented).</li>
</ul>
</details>

<details>
<summary><strong>4. Encryption (optional)</strong></summary>
<ul>
  <li>End-to-end encryption using symmetric or asymmetric keys is planned but might not be done due to time constraints.</li>
</ul>
</details>

<H2>Current Tech Stack</H2>
<ul>
  <li><strong>Language:</strong> Java</li>
  <li><strong>UI:</strong> JavaFX with FXML</li>
  <li><strong>Networking:</strong> Java Sockets (TCP/UDP)</li>
  <li><strong>Modules:</strong> Json-Parser (not added yet), Encryption (not added), Sockets library</li>
</ul>

<H2>Distribution of the Work</H2>

<ul>
  <li><strong>Constantin Kolomiiets (Kostia)</strong> – FXML and Connector files (handling user interactions and connecting frontend to backend), TicTacToe integration, event handling</li>
  <li><strong>Anton Kalašnikov</strong> – Event handling, Messaging API, Internal module interactions</li>
</ul>

<H2>Work Progress</H2>
<H3>What's Already Done? </H3>
<ul>
  <li>Program structure - all classes (and some of their methods)</li>
  <li>Basis for an event-driven architecture</li>
  <li>UI layout & respective FXML component files (starting page, public/private chat, options, TicTacToe)</li>
  <li>Implementing multithreading</li>
  <li>Peer discovery (using local network broadcasting)</li>
  <li>Implementing reader & sender (JSON parsing)</li>
  <li>UI improvement - making it simplistic and intuitive</li>
  <li>Implementing TicTacToe middleware</li>
</ul>

<H3>What’s Next? </H3>
<ul>
  <li>Implementing message encryption</li>
  <li>Implementing message deletion</li>
</ul>

<H3>Some Possible Additions: </H3>
<ul>
  <li>Implementing other minigames (Reversi)</li>