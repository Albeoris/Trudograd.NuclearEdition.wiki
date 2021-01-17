## Better camera control

Now you can follow the character by holding down the **Move camera to the character** button (**Tab**).

## Better highlight containers and doors
Changed highlight color of environment objects.
* **Empty** containers and robbed bodies - **Gray**.
* **Locked** containers or doors - **Violet**.

<br/>_**KB:** Not working for scripted objects like the First Door_

## Better scanner

Changes behavior when a character is holding a scanner in the main slot.
Some changes are **turned off by default**. To enable them you need to edit the [[configuration file|Features/Configuration]].

<br/>Now you can switch to highlighting mode from scanner mode without removing it from your hands.
<br/><br/>

### `Scanner.DoNotHighlightEmptyContainers = true`

| Val | Behavior                                     |
| - | ---------------------------------------------- |
| false | empty containers will be highlighted               |
| **true** | 🌟 empty containers will not be highlighted |
<br/>

### `Scanner.DoNotHighlightItems = Trash Item 1; Trash Item 2`

Turns off the highlighting of specified items when the scanner is on.

## Auto-lockpick
Hold **Alt** (**Highlight**) and **click** on a **locked** container or door to send a character with maximum skill of lock picking.