My current idea for the shop is to have selling and buying just by clicking an item. To buy you click an item from the shop, to sell you click something from the player's inventory.
I see this working easily, having two lists that will be added and removed. I wouldn't want the shop window to redraw on every update call.
- I would need some way to differentiate when the shop has been interacted with because then it will need to update

Issue:
With the way, I'm thinking and the layout I have in mind, there would be no way to sell more the one at a time, depending on how many items a player can get in a stack

<img src="https://user-images.githubusercontent.com/71109231/225175602-73889552-cc6b-4b67-be19-d85104e0537d.jpg" width = "500" height = "300">

An Idea:
I will probably build out the shop simply at first, but if I have the time I have an idea
Having the screen have two additional squares one for the inventory and one for the stone
when an item is clicked from either it will become the item on deck and fill up whichever side respected slot
If there is one you can then click a buy or sell button, potentially if you click an item from your inventory that is already on deck it will go to the on-deck icon, then allowing the player when hitting the sell button to sell multiple (They are still technically clicking one at a time)

<img src="https://user-images.githubusercontent.com/71109231/225175635-09b5d56f-bffb-4d27-a2c1-22488bdb1f01.jpg" width = "500" height = "300">
