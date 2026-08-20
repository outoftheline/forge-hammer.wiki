Here you can view all the buildings in your city, in your inventory, and even additional buildings you don't own (yet). They are ranked by a ranking system you can customise yourself for your ambitions and needs. You open this by clicking the [Settings Button](https://github.com/outoftheline/forge-hammer/wiki/Building-Efficiency-Rating#evaluation-method) <img width="53" height="23" src="https://github.com/user-attachments/assets/dc6feebe-6cd2-456a-9d46-5cdb917047a6" /> top right.

This button <img width="22" height="21" src="https://github.com/user-attachments/assets/3fd35ede-22c4-4972-9008-59e67798158b" /> will free the box from inside the browser and you can position it anywhere on your screen.

You can export the buildings list you view here: 

<img width="168" height="82" alt="Bildschirmfoto 2026-08-05 um 14 13 39" src="https://github.com/user-attachments/assets/835445a0-5d20-4c5f-a60d-feff38433455" />


## The Buildings List

You open the list by clicking the menue icon for the building efficiency rating <img width="25" height="25" alt="buildings-icon" src="https://github.com/user-attachments/assets/31b4d007-8a94-494d-a84e-5e32f57c155e" />. There is a menue on top that will let you customise the view to your liking:
* **Value/Tile**: Toggles if you see the Boosts as a value by tile or total
* **Search Field**: lets you search for buildings, the matching names will change the font color to white.
* **Only Highlights** will show only your highlighted lines (highlight by clicking on a line, the name of the building will change the color to orange) and those found with search in the list.
* **GBs** <img width="25" height="25" alt="Bildschirmfoto 2026-08-05 um 08 06 27" src="https://github.com/user-attachments/assets/b36a987f-3789-4358-9180-7207f67b3f37" />: Will Include GBs in the List.
* **Inventory** <img width="31" height="25" alt="Bildschirmfoto 2026-08-05 um 08 06 45" src="https://github.com/user-attachments/assets/5c6d9275-3d2c-4edc-bb8d-74b5b0bd9f39" />: Tick this to include the buildings that are in the inventory only. When you tick this, you also get a field to set a **Minimum Score** for those items and to include the ascended/limited buildings <img width="25" height="25" alt="Bildschirmfoto 2026-08-05 um 08 07 02" src="https://github.com/user-attachments/assets/c952cb87-ba32-4d13-a12f-21c0b940cf76" />
. The score for the buildings in the inventory will have the font color orange, and the Name written in italic. There is also a column with the inventory symbol on top, that will show a number, if you have more of it in the inventory. Hovering the number will show you how you can build it.

<img src="https://github.com/user-attachments/assets/0c5293e0-61c8-4e93-9834-edf93d382893" />


* **Allies** <img width="25" height="25" alt="Bildschirmfoto 2026-08-05 um 08 07 32" src="https://github.com/user-attachments/assets/d8274f96-f898-473a-8e4a-d48fdb0d098c" />: Will include the boosts of the ally sitting in the building in the values.
* **Size** lets you enter a number and the list will only show buildings that need that number of tiles.

You can sort the list by any column by clicking on it.

<img src="https://github.com/user-attachments/assets/23372d0f-7f20-4d6d-82ee-80d706bf08da" />

When you hover with your mouse over a building you will see detailed information about it.  

<img src="https://github.com/user-attachments/assets/ca39b9a4-50b5-4413-b293-ca50f14e98d1" />
 

* You can also add buildings to your list, you do not own, by selecting them in the list of all buildings, tht will open when you click the **Add Building** Button:

<img src="https://github.com/user-attachments/assets/ded38c1d-e42e-4f80-808c-4ef21697b77d" />

<img src="https://github.com/user-attachments/assets/520b780a-e747-4b42-8e2b-257c152d203d" />

* The **Score Modifier** lets you adjust a calculated score for a building:

<img src="https://github.com/user-attachments/assets/94c0be45-ab7e-4352-8fb5-3d96dc8542a2" />

<img src="https://github.com/user-attachments/assets/6ac68ca3-6dcf-44d2-a552-81bebacb13c1" />


## Evaluation Method

The efficiency score is calculated by comparing each building's actual output against your expected daily value per tile.

`Score = (Output ÷ Expected value) ÷ (Tiles + 1 where road is required*) × 100`

(e.g., 20 FP ÷ 10 FP expected ÷ 2 tiles = 1 × 100 = Score: 100)

_*) Buildings with only 1 tile will have 0.5 added for road requirements_

### Ask yourself two questions when chosing values:
- *Is this important to me?* If **no**, do not evaluate it: Either uncheck it or put a `0` if you want to see it in the rating table for reference (e.g. population requirements)
- *What is a good enough per-tile output?* You will see the per-tile value of the best buildings in your city when you hover the input to get a feeling of them. If you care a lot about Forge Points, a good enough value would be lower than the best buildings, because you'll want to collect many. You can always switch back to the rating table, activate the value/tile view, sort the table by the column you want to find a good value for and choose a number of a building as your baseline.

<img src="https://github.com/user-attachments/assets/bfb42301-26c5-4364-a98b-bf6068670ef2" />

If you have more than one of the same building, only the highest era will be evaluated.
For chain buildings the whole chain is treated as one single building. For sets it is assumed that all parts are fully connected.