<h2>Event System and Debugging</h2>
<h3>Event-Based Communication</h3>
<p>The system relies heavily on event-driven communication to maintain a decoupled architecture. Core events include:</p>
<ul>
    <li><code>OnInteractPressed</code>: Triggered when the player presses the interact key.</li>
    <li><code>OnInteractionEnter</code>: Fired when an interactable object is detected within the player’s range.</li>
    <li><code>OnInteractionExit</code>: Fired when an interactable object is no longer within range.</li>
    <li><code>OnTransactionInitiation</code>: Handles inventory transactions for interactive objects.</li>
    <li><code>OnInventoryChange</code>: Updates UI elements when inventory items are collected or used.</li>
</ul>

<h3>Debug Logging and Debugging Strategies</h3>
<p>To assist with troubleshooting, a structured debugging approach is implemented:</p>
<ul>
    <li><strong>Debug Logs:</strong> The system uses a dedicated debug logger (<code>DebugLogger</code>) to track events, interactions, and errors.</li>
    <li><strong>Verbose Logging:</strong> Developers can enable verbose mode to see detailed interaction flow, including raycast hits and event triggers.</li>
    <li><strong>Raycasting Visualization:</strong> The interaction system draws debug rays in the Unity editor to visualize the detection process.</li>
    <li><strong>Error Handling:</strong> Logs missing dependencies or incorrectly configured interactables, ensuring smooth debugging.</li>
</ul>

<p>By implementing these debugging strategies, developers can efficiently diagnose and resolve issues in the interaction system.</p>