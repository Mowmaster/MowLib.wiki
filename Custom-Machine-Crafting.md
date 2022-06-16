![image](https://user-images.githubusercontent.com/10681506/174065508-445e2a73-785d-403e-944a-7673ee00b3ad.png)


### MowLib adds some default recipes, and base machine block/ block entity/ block entity render classes that allow mods using MowLib to effectively craft dynamic machines.


- [Base Type Recipes](https://github.com/Mowmaster/MowLib/wiki/Base-Type-Recipes) These recipe works on blocks that `extend` the classes `BaseMachineBlock` and `BaseWorkstationBlock` and the recipe will turn the input block into any other output block. Ideally that output block will `extend` either `BaseBuiltFueledMachineBlock` or `BaseBuiltMachineBlock`

- [Item Hint Recipe](https://github.com/Mowmaster/MowLib/wiki/Item-Hint-Recipe) This is mainly text stuff used when the [[Repair Note]] is used on either of the `BaseBuiltFueledMachineBlock` or `BaseBuiltMachineBlock` blocks.


- [Repair Items Recipes](https://github.com/Mowmaster/MowLib/wiki/Repair-Items-Recipes) This is which items can be inserted into an incomplete  `BaseBuiltFueledMachineBlock` or `BaseBuiltMachineBlock` block, in order to "repair" it to complete the machine. There should also be an associated config in mods using this system to modify the BlockEntity to also allow the amount of "repair" items necessary to have item slots.


- [Render Item Recipe](https://github.com/Mowmaster/MowLib/wiki/Render-Item-Recipe) This controls if the inserted items (Both "repair" items and items used as ingredients in the machine) can get rendered on the block in some way, it can control the rendered items size, position, and if it renders flat (items) or 3d (blocks)

