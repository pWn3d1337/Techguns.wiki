# Minetweaker support

as of version 1.2_alphatest3 Techguns has support for minetweaker3.

Example file:
 
    import mods.techguns.AmmoPress;
    import mods.techguns.ChargingStation;
    import mods.techguns.MetalPress;
    import mods.techguns.ChemLab;
    import mods.techguns.Fabricator;
    import mods.techguns.ReactionChamber;
    import mods.techguns.OreCluster;
    import minetweaker.item.IItemStack;
    
    AmmoPress.addPowder(<ore:logWood>);
    
    AmmoPress.removeMetal2(<ore:ingotIron>);
    
    ChargingStation.addRecipe(<minecraft:gunpowder>,<minecraft:redstone>,1000);
    ChargingStation.addRecipe("logWood",<minecraft:nether_star>,100000);
    
    ChargingStation.removeRecipe("itemGunpowder");
    
    MetalPress.addRecipe("logWood","logWood",<minecraft:planks> * 12,false);
    MetalPress.addRecipe(<minecraft:gunpowder>,"blockGlass",<minecraft:planks>*3,true);
    
    MetalPress.removeRecipe(<minecraft:gunpowder>,"blockGlass",<minecraft:planks>);
    
    
    ChemLab.addRecipe(<minecraft:gunpowder>*5,2,<minecraft:planks>*3,1,<liquid:lava>*250,false,<minecraft:coal>*7,<liquid:water>*1000,17);
    
    ChemLab.addRecipe(<minecraft:gunpowder>*5,2,<minecraft:dirt>,0,<liquid:lava>*250,false,null,<liquid:water>*1000,17);
    
    ChemLab.addRecipe(<minecraft:redstone>*5,2,"logWood",1,<liquid:lava>*250,false,<minecraft:coal>*7,<liquid:water>*0,17);
    
    ChemLab.removeRecipe(null,<liquid:oil>);
    ChemLab.removeRecipe(null,<liquid:water>);
    ChemLab.removeRecipe(<minecraft:leather>,null);
    
    Fabricator.addRecipe(<minecraft:gunpowder>*5,1, <minecraft:planks>*5,3, <minecraft:coal:0>,1, "logWood",2, <minecraft:diamond>*2);
    Fabricator.addRecipe("ingotGold",1, "itemGunpowder",3, <minecraft:coal:0>,1, "dustRedstone",2, <minecraft:diamond>*2);
    
    Fabricator.removeRecipe(<Techguns:TechgunsAmmo:108>);
    
    var outputs = [<minecraft:log>] as IItemStack[];
    ReactionChamber.addRecipe(<minecraft:planks>,<liquid:water>,outputs,<Techguns:TechgunsAmmo:98>,5, 3, 7, 2, 4, 1000,0.0, "BREAK_ITEM", 25000);
    
    ReactionChamber.removeRecipe(<minecraft:redstone_block>, <liquid:lava>);
    
    
    OreCluster.addOreCluster(0,<minecraft:planks>,1,0.4,0.4,0.0,3,0.5,2.5);