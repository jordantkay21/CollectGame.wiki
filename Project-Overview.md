<h2>Brief Description</h2>
<p>This project is an event-driven object interaction system for a third-person game in Unity. The system enables players to interact with various objects such as doors, buttons, and terminals seamlessly. It is designed to be easily configurable, allowing developers to expand interaction logic with minimal effort.</p>

<h2>Goals and Objectives</h2>
<ul>
    <li>Implement a robust and flexible interaction system for a third-person game.</li>
    <li>Utilize event-driven programming to decouple interaction logic from specific game objects.</li>
    <li>Provide an intuitive input system for triggering interactions.</li>
    <li>Support transaction-based interactions with inventory items (e.g., using a keycard to unlock doors).</li>
    <li>Implement a modular UI system to display interaction prompts and inventory status.</li>
    <li>Include a spawning system to dynamically generate interactive objects.</li>
</ul>

<h2>How the Interaction System Works</h2>
<p>The interaction system operates by detecting interactable objects within the player's view range. It relies on a raycasting mechanism to determine whether the player can interact with an object. The system consists of several core components:</p>

<ol>
    <li>
        <strong>Input Handling:</strong>
        <ul>
            <li><code>InputManager</code> listens for user input (e.g., pressing the interact key) and triggers interaction events.</li>
        </ul>
    </li>
    <li>
        <strong>Interaction Management:</strong>
        <ul>
            <li><code>InteractionManager</code> detects interactable objects within range and manages interaction state.</li>
            <li><code>Interactable</code> serves as the base class for all interactive objects, defining common interaction logic.</li>
        </ul>
    </li>
    <li>
        <strong>Interactable Objects:</strong>
        <ul>
            <li><code>Button</code>, <code>Door</code>, and <code>Terminal</code> inherit from <code>Interactable</code> and define specific interaction behaviors.</li>
        </ul>
    </li>
    <li>
        <strong>Inventory System:</strong>
        <ul>
            <li><code>InventoryManager</code> tracks collected items (e.g., keycards) and verifies transaction requirements.</li>
            <li><code>Keycard</code> represents a collectible item that can be used to unlock doors.</li>
        </ul>
    </li>
    <li>
        <strong>UI System:</strong>
        <ul>
            <li><code>UIManager</code> displays interaction prompts when the player approaches an interactable object.</li>
            <li><code>InventoryUI</code> updates the player’s inventory count.</li>
        </ul>
    </li>
    <li>
        <strong>Spawning System:</strong>
        <ul>
            <li><code>SpawnManager</code> dynamically spawns objects like keycards at predefined spawn points.</li>
        </ul>
    </li>
</ol>

<p>By combining these components, the interaction system ensures a smooth and immersive gameplay experience. Developers can extend the system by adding new interactable objects, modifying the UI, or expanding inventory functionality.</p>