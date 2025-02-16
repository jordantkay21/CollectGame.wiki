<h2>Core Systems</h2>

<h3>Input System</h3>
<p>The <code>InputManager</code> is responsible for handling player inputs. It detects when the interaction key (default: <code>E</code>) is pressed and triggers interaction events accordingly.</p>

<h3>Interaction System</h3>
<p>The interaction system consists of the <code>InteractionManager</code> and <code>Interactable</code> classes. It uses raycasting to determine which objects are interactable and manages event-driven interactions.</p>
<ul>
    <li><code>InteractionManager</code> detects interactable objects and manages interaction state.</li>
    <li><code>Interactable</code> serves as the base class for all interactive objects, defining common interaction logic.</li>
    <li>The <code>GetDisplayMessage()</code> method updates UI prompts to show interaction options.</li>
</ul>

<h3>Interactable Objects</h3>
<p>Developers can create new interactable objects by extending the <code>Interactable</code> class. Existing objects include:</p>
<ul>
    <li><code>Button</code>: Triggers UnityEvents when pressed.</li>
    <li><code>Door</code>: Implements lock/unlock and open/close mechanics.</li>
    <li><code>Terminal</code>: Can be used for actions like unlocking doors.</li>
</ul>

<h3>Inventory System</h3>
<p>The inventory system manages collectible items and transaction-based interactions:</p>
<ul>
    <li><code>InventoryManager</code>: Tracks keycards and verifies transaction requirements.</li>
    <li><code>Keycard</code>: Represents a collectible item that can be used to unlock doors.</li>
    <li>The transaction logic in <code>Interactable</code> ensures that required items are deducted when interactions occur.</li>
</ul>

<h3>UI System</h3>
<p>The UI system displays interaction prompts and inventory status:</p>
<ul>
    <li><code>UIManager</code>: Handles display messages when the player approaches an interactable object.</li>
    <li><code>InventoryUI</code>: Updates the inventory count display.</li>
</ul>

<h3>Spawning System</h3>
<p>The spawning system dynamically generates interactable objects:</p>
<ul>
    <li><code>SpawnManager</code>: Spawns objects like keycards at predefined locations.</li>
    <li><code>ItemSpawnPoint</code> and <code>SpawnablePoint</code>: Define where objects appear in the world.</li>
    <li><code>SpawnableType</code>: Manages different types of spawnable objects.</li>
</ul>

<p>By combining these components, the interaction system ensures a smooth and immersive gameplay experience. Developers can extend the system by adding new interactable objects, modifying the UI, or expanding inventory functionality.</p>