**Tool Lib** is an easy way to add new tools. First thing you need to do is to define a material (this is example for wood in minecraft):  
`mcwood = ForgeV4.addMaterial(0.3, 0, 0, {[3]=2.25}, {[1]=1.1,[2]=1.1,[3]=1.1}, {[1]=0.7,[2]=0.7,[3]=0.7]}, {}, {[1]=3.2,[2]=3.2,[3]=3.2}, 0, 59)`  
* **0.3** - Punch Interval - how long do you wait to attack one more time.  
* **0** - Drop Level - I don't know what is this but in MineTest all wooden tools have 0.  
* **0** - Damage - Shovel 0+1, Pick 0+2, Axe 0+3, Sword 0+4.  
* **Next 5 fields** - speeds for pick, axe, shovel, shears and sword. Please contact if you know those better.  
* **0** - Level - you cannot collect obsidian (level 3) by wood or stone or iron pickaxe.  
* **59** - Durability - how much blocks you can collect by tool.
  
Next that you'll do is adding the tool:  
`ForgeV4.addPickaxe(mcwood, "Wooden Pickaxe", "minecraft:270", "minecraft_wooden_pickaxe.png")`  
* **mcwood** - The material definition.  
* **Wooden Pickaxe** - Tool name.  
* **minecraft:270** - Item ID (like default:pick_wood for vanilla pick)  
* **minecraft_wooden_pickaxe.png** - tool texture  
  
You add other tools the same way:  
`ForgeV4.addAxe(mcwood, "Wooden Axe", "minecraft:271", "minecraft_wooden_axe.png")`  
`ForgeV4.addShovel(mcwood, "Wooden Shovel", "minecraft:269", "minecraft_wooden_shovel.png")`  
`ForgeV4.addSword(mcwood, "Wooden Sword", "minecraft:268", "minecraft_wooden_sword.png")`  
`ForgeV4.addShears(mcwood, "Wooden Shears (what?!)", "minecraft:368_1", "minecraft_madness_wooden_shears.png")`  
`ForgeV4.addHoe(mcwood, "Wooden Hoe", "minecraft:290", "minecraft_wooden_hoe.png")`  