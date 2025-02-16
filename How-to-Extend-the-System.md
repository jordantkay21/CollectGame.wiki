<h2>How to Extend the System</h2>
<h3>Adding New Interactable Objects</h3>
<p>To create a new interactable object, follow these steps:</p>
<ul>
    <li>Inherit from the <code>Interactable</code> class.</li>
    <li>Override the <code>Interact</code> method to define the object's behavior.</li>
    <li>Override <code>GetDisplayMessage</code> to provide a relevant UI prompt.</li>
    <li>Register the new interactable object in the <code>InteractionManager</code>.</li>
</ul>

<h3>Expanding the Inventory System</h3>
<p>To add a new inventory item:</p>
<ul>
    <li>Define a new item type in <code>ItemType</code> enum.</li>
    <li>Create a new class inheriting from <code>IItem</code> and implement required methods.</li>
    <li>Update <code>InventoryManager</code> to track the new item.</li>
    <li>Ensure that <code>Interactable</code> and <code>Transaction</code> logic supports the new item.</li>
</ul>

<h3>Modifying the UI to Support New Interactions</h3>
<p>To extend the UI system:</p>
<ul>
    <li>Update <code>UIManager</code> to handle new interaction types.</li>
    <li>Modify <code>InventoryUI</code> to display new items or status indicators.</li>
    <li>Add new UI elements such as pop-ups or animations to enhance feedback.</li>
</ul>