## How to add a new item to the cash shop

1. After the program has been set up correctly, open the ``Server`` Menu, pick ``Cash Shop``
![00-CashShopMenu](https://github.com/ZeromusXYZ/AAEmu-Tools/assets/8280756/da68762d-1325-480d-b1de-274870fe881e)

1. Create a new **SKU** for the item by picking a existing item to base your new item on.
For my example, I'll be using one of the canvas items.
![01-SelectItemToBaseSettingsOn](https://github.com/ZeromusXYZ/AAEmu-Tools/assets/8280756/6ba428ae-1f1b-4142-91a5-c0b1f296960b)

1. Change the **Item ID** to the new item you want to add. I'll be using *417 (Bound Hereafter Stone)* as a example.
Then remove the existing **Shop Entry Id** number, and leave it **blank**.
Next click the **New** button to the right on the **SKU** field to generate a new **SKU** number.
Set the price you want (I used 25 credits here), and then press the **Add as new** button at the bottom-right.
![02-AddInfoForNewItem](https://github.com/ZeromusXYZ/AAEmu-Tools/assets/8280756/38b9c26e-9b9c-4399-a15a-fe54ad6a26b2)

1. On the **Shop Item** tab page you can verify that the item was created.
![03-NewShopAutoCreated](https://github.com/ZeromusXYZ/AAEmu-Tools/assets/8280756/d1b1d6a6-6a81-4e0c-87cf-1c5361db511f)

1. Open the **Shop Tab Settings** tab, and select the menu and sub-menu where you want to add the new item to.
Then you can drag-and-drop the new item from the list on the left, to where you want it to be on the sub-menu.
![04-DragAndDropNewItemIntoTheMenu](https://github.com/ZeromusXYZ/AAEmu-Tools/assets/8280756/91d94aa8-ffb4-4f8e-a95b-ee5a872089a9)

1. You can see the new item added to the sub-menu.
![05-ItemAddedToMenu](https://github.com/ZeromusXYZ/AAEmu-Tools/assets/8280756/f181273d-aea9-4471-b0a1-b003d7885c1c)

1. For shop consistency we want to also add this item to the **All** sub-menu.
You can easily do this by opening the sub-menu for it, and then using the **Auto-Create this tab** button at the bottom.
This will ask you if you want to automatically create the contents of this tab. This can be used on some of the other tabs to. The button will only be enabled on those tabs.
After clicking the button the program will ask if you are sure you want to overwrite the entire sub-menu you are on. Pick yes.
![06-GoAllItemsSubMenu](https://github.com/ZeromusXYZ/AAEmu-Tools/assets/8280756/9b3fb79a-2e26-4c1c-be42-c526e74dfa9f)

1. You will see that our example *Bound Hereafter Stone* is now also on the **All** sub-menu
![07-CheckAutoAddedITems](https://github.com/ZeromusXYZ/AAEmu-Tools/assets/8280756/dc33074b-4603-480e-87a0-3362ee709ed8)

1. Since selling one stone at a time, isn't really efficient, we will want to add another option to buy 5 at a time.
Go back to the **SKUs** tab and select the item we had just created.
Just like creating a new item, press the **New** button on the top right, but this time, do not remove the **Shop Entry Id** as we want to add this option to the same selection in the shop.
Next we modify some settings. Change the amount of items you get to 5, change the total price to 125 (5 x 25 we used previously) and lastly we want to give a discount to the player for buying more than one at a time. To do this, simply entry the discounted price value you want. I used 100 credits here which results in a -20% discount compared to buying it as singles.
Lastly, you press the **Add as new** button to finalize adding this item.
![08-AddingMultipleSelections](https://github.com/ZeromusXYZ/AAEmu-Tools/assets/8280756/60e59875-893c-4581-b003-9fd1d1802788)

1. You can verify this shop selection now has two entries by checking the **Shop Items** tab.
![09-AddSecondEntryResult](https://github.com/ZeromusXYZ/AAEmu-Tools/assets/8280756/edf2a8db-c198-4a4b-a9c5-f0cd43dc312a)

1. And as a final step, this is how it looks like in the actual in-game shop.
![10-ResultInGame](https://github.com/ZeromusXYZ/AAEmu-Tools/assets/8280756/db9ed2c7-5360-4a1f-8e28-97dc9aad6b79)


