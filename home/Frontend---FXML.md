---
title: Frontend - FXML
---










<H2>Frontend - FXML</H2>

<em>The frontend part of the project consists of individual FXML pages controlled by their corresponding Controller files.</em>

<details>
<summary><strong>🎮 Controller Files & Event Handling</strong></summary>

<ul>
  <li>Each FXML file is paired with an <code>FXML Controller</code> Java class.</li>
  <li>When switching between pages, a central <code>UI Controller</code> class is responsible for opening the pages. Except for the <code>Fatal Error</code> and <code>TicTacToe</code> pages, all pages are opened in the same stage/window.</li>
  <li><code>UI Controller</code> class also manages centrally set aspects of the UI, such as dark mode. It applies some of the settings and parameters when loading the page (<code>darkMode</code>), while other can be set dynamically when receiving an application event from the central event handler (<code>userList</code> or <code>messageHistory</code>). </li>
  <li>When some aspect of the UI needs to be managed centrally from one <code>FXML Controller</code>, the information is given to the <code>UI Controller</code>, which adapts necessary changes. For example, dark mode is set in the <code>Options</code> page, a dark mode switch is set to <code>true</code>. </li>
  <li>Controller files contain <strong>UI event handlers</strong> that respond to user interactions such as button clicks or setting changes. These changes might be passed to backend through the application event handlers. </li>
</ul>

Example of a UI event handler (gets message from the text area and sends to an application event handler -> API, message history)

<em><code>Public chat controller</code> (activated in response to the "Send" button click)</em>
<pre><code class="language-java">
@FXML
protected void onSendButtonClick(ActionEvent event) {
    String content = messageArea.getText().replaceAll("\\n+$", "");;
    ...
    sendMessage(content);
}

private void sendMessage(String content) {
    SendPublicMessageEvent messageSendEvent = new SendPublicMessageEvent();
    messageSendEvent.setInput(content);
    EventHandler.getInstance().handleEvent(messageSendEvent);
}
</code></pre>

Example of dynamically changing UI when new application event was received in the UI controller.

<em><code>Add peer command</code> (activated in response to the <code>AddPeerEvent</code>)</em>
<pre><code class="language-java">
public class CommandAddPeer implements ICommand {
    private final UiController uiController;
    public CommandAddPeer(UiController uiController) {
        this.uiController = uiController;
    }

    @Override
    public void execute(Event<?, ?> input) {
        uiController.updatePeer();
    }
}
</code></pre>
<em><code>UI controller</code></em>
<pre><code class="language-java">
public void updatePeer() {
        logger.info("Peer list updated");
        String selectedUserID = null;
        ...
        if (currentPage == Page.PUBLIC_CHAT) {
            publicChatController.setNewUserList(peerList);
            publicChatController.setLabel(peerList.length);
        }
        ...
    }
</code></pre>
<em><code>Public chat controller</code></em>
<pre><code class="language-java">
 public void setNewUserList(Peer[] peerList) {
        Platform.runLater(() -> { // NOTE: used when another thread needs to update the JavaFX user interface
            userList.getItems().clear();
            for(Peer peer : peerList) {
                userList.getItems().add(peer.getUserName());
            }
            userList.scrollTo(userList.getItems().size() - 1);
        });
    }
</code></pre>
</details>

<details>
<summary><strong>🎨 Styling with CSS</strong></summary>
<em>Example of used design pattern:</em>
![image](uploads/6aad8347b5b17a218888130d8a13cc13/image.png){width=398 height=249}
<ul>
  <li>FXML files are styled using CSS to enhance the visual design of the chat interface.</li>
  <li>The <code>styleClass</code> variable in controllers manages dynamic styling (e.g., switching themes).</li>
</ul>

<ul>
  <li><strong>MainOptionController</strong> is the parent controller and manages the overall appearance of the chat.</li>
  <li>Changes made in the Options menu can affect multiple FXML views via shared styles (e.g.  dark mode).</li>
</ul>

</details>

<details>
<summary><strong>📁 Interface Structure</strong></summary>

<ul>
  <li><strong>Main Menu:</strong> Initial screen where the user sets their username and (optionally) the port.</li>
  <li><strong>Options:</strong> Settings panel affecting the appearance and other aspects of the UI. For now, dark mode and user sorting options are implemented.</li>
  <li><strong>Private Chat:</strong> One-on-one chat interface, including a user sidebar. Clicking a user opens a conversation.</li>
  <li><strong>Public Chat:</strong> Shared space for all users to communicate simultaneously.</li>
  <li><strong>TicTacToe:</strong> Game page accessible from a private chat, allowing two users to play tic-tac-toe.</li>
</ul>

</details>
