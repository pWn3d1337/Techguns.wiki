# Minetweaker support

as of version 1.2_alphatest3 Techguns has support for minetweaker3.

## Ammo Press:

Has 3 lists that state what items can be used in each input slot. Minetweaker's oredict entries work here. 
**Rules:** Don't add the same item to two different lists, this won't work with automation

    @ZenClass("mods.techguns.AmmoPress")
    public class AmmoPressTweaker {
	
	@ZenMethod
	public static void addMetal1(IIngredient input){
		MineTweakerAPI.apply(new addInputAction(input, (byte)0));
	}
	
	@ZenMethod
	public static void addMetal2(IIngredient input){
		MineTweakerAPI.apply(new addInputAction(input, (byte)1));
	}
	
	@ZenMethod
	public static void addPowder(IIngredient input){
		MineTweakerAPI.apply(new addInputAction(input, (byte)2));
	}
	
	@ZenMethod
	public static void removeMetal1(IIngredient input){
		MineTweakerAPI.apply(new removeInputAction(input, (byte)0));
	}
	
	@ZenMethod
	public static void removeMetal2(IIngredient input){
		MineTweakerAPI.apply(new removeInputAction(input, (byte)1));
	}
	
	@ZenMethod
	public static void removePowder(IIngredient input){
		MineTweakerAPI.apply(new removeInputAction(input, (byte)2));
	}
**Examples:**

    AmmoPress.addPowder(<ore:logWood>);
    AmmoPress.removeMetal2(<ore:ingotIron>);

## Metal Press
    @ZenClass("mods.techguns.MetalPress")
    public class MetalPressTweaker {

	@ZenMethod
	public static void addRecipe(IItemStack input1,IItemStack input2, IItemStack output, boolean allowSwap){
		MineTweakerAPI.apply(new addInputAction(TGMineTweakerHelper.toItemStackOreDict(input1),TGMineTweakerHelper.toItemStackOreDict(input2),allowSwap,output));
	}
	@ZenMethod
	public static void addRecipe(String input1,IItemStack input2, IItemStack output, boolean allowSwap){
		MineTweakerAPI.apply(new addInputAction(TGMineTweakerHelper.toItemStackOreDict(input1),TGMineTweakerHelper.toItemStackOreDict(input2),allowSwap,output));
	}
	@ZenMethod
	public static void addRecipe(IItemStack input1,String input2, IItemStack output, boolean allowSwap){
		MineTweakerAPI.apply(new addInputAction(TGMineTweakerHelper.toItemStackOreDict(input1),TGMineTweakerHelper.toItemStackOreDict(input2),allowSwap,output));
	}
	@ZenMethod
	public static void addRecipe(String input1,String input2, IItemStack output, boolean allowSwap){
		MineTweakerAPI.apply(new addInputAction(TGMineTweakerHelper.toItemStackOreDict(input1),TGMineTweakerHelper.toItemStackOreDict(input2),allowSwap,output));
	}
	
	
	@ZenMethod
	public static void removeRecipe(IItemStack output){
		MineTweakerAPI.apply(new removeInputAction((ItemStackOreDict)null,(ItemStackOreDict)null,output));
	}
	
	@ZenMethod
	public static void removeRecipe(String input1,String input2, IItemStack output){
		MineTweakerAPI.apply(new removeInputAction(TGMineTweakerHelper.toItemStackOreDict(input1),TGMineTweakerHelper.toItemStackOreDict(input2),output));
	}
	@ZenMethod
	public static void removeRecipe(IItemStack input1,String input2, IItemStack output){
		MineTweakerAPI.apply(new removeInputAction(TGMineTweakerHelper.toItemStackOreDict(input1),TGMineTweakerHelper.toItemStackOreDict(input2),output));
	}
	@ZenMethod
	public static void removeRecipe(String input1,IItemStack input2, IItemStack output){
		MineTweakerAPI.apply(new removeInputAction(TGMineTweakerHelper.toItemStackOreDict(input1),TGMineTweakerHelper.toItemStackOreDict(input2),output));
	}
	@ZenMethod
	public static void removeRecipe(IItemStack input1,IItemStack input2, IItemStack output){
		MineTweakerAPI.apply(new removeInputAction(TGMineTweakerHelper.toItemStackOreDict(input1),TGMineTweakerHelper.toItemStackOreDict(input2),output));
	}

**Examples:**

    MetalPress.addRecipe("logWood","logWood",<minecraft:planks> * 12,false);
    MetalPress.addRecipe(<minecraft:gunpowder>,"blockGlass",<minecraft:planks>*3,true);
    
    MetalPress.removeRecipe(<minecraft:gunpowder>,"blockGlass",<minecraft:planks>);
    
## Charging Station

RFAmount is the total amount of RF required for charging, speed is dependant on RFAmount.

    @ZenClass("mods.techguns.ChargingStation")
    public class CharginStationTweaker {
		
	@ZenMethod
	public static void addRecipe(IItemStack input, IItemStack output, int RFAmount){
		MineTweakerAPI.apply(new addInputAction(new ItemStackOreDict(MineTweakerMC.getItemStack(input)), MineTweakerMC.getItemStack(output), RFAmount));
	}

	@ZenMethod
	public static void addRecipe(String input, IItemStack output, int RFAmount){
		MineTweakerAPI.apply(new addInputAction(new ItemStackOreDict(input), MineTweakerMC.getItemStack(output), RFAmount));
	}
	
	@ZenMethod
	public static void removeRecipe(IItemStack input){
		MineTweakerAPI.apply(new removeInputAction(new ItemStackOreDict(MineTweakerMC.getItemStack(input))));
	}

	@ZenMethod
	public static void removeRecipe(String input){
		MineTweakerAPI.apply(new removeInputAction(new ItemStackOreDict(input)));
	}

Examples:

    ChargingStation.addRecipe(<minecraft:gunpowder>,<minecraft:redstone>,1000);
    ChargingStation.addRecipe("logWood",<minecraft:nether_star>,100000);
    
    //Removes recipe with input gunpowder
    ChargingStation.removeRecipe("itemGunpowder");

# ChemLab

    @ZenClass("mods.techguns.ChemLab")
    public class ChemLabTweaker {

	@ZenMethod
	public static void addRecipe(String input1,int amount1,String input2,int amount2, ILiquidStack fluidIn, boolean allowSwap, IItemStack output, ILiquidStack fluidOut, int rfTick){
		MineTweakerAPI.apply(new addInputAction(TGMineTweakerHelper.toItemStackOreDict(input1),amount1,TGMineTweakerHelper.toItemStackOreDict(input2),amount2,fluidIn,allowSwap,output, fluidOut,rfTick));
	}
	
	@ZenMethod
	public static void addRecipe(IItemStack input1,int amount1,String input2,int amount2, ILiquidStack fluidIn, boolean allowSwap, IItemStack output, ILiquidStack fluidOut, int rfTick){
		MineTweakerAPI.apply(new addInputAction(TGMineTweakerHelper.toItemStackOreDict(input1),amount1,TGMineTweakerHelper.toItemStackOreDict(input2),amount2,fluidIn,allowSwap,output, fluidOut,rfTick));
	}
	
	@ZenMethod
	public static void addRecipe(String input1,int amount1,IItemStack input2,int amount2, ILiquidStack fluidIn, boolean allowSwap, IItemStack output, ILiquidStack fluidOut, int rfTick){
		MineTweakerAPI.apply(new addInputAction(TGMineTweakerHelper.toItemStackOreDict(input1),amount1,TGMineTweakerHelper.toItemStackOreDict(input2),amount2,fluidIn,allowSwap,output, fluidOut,rfTick));
	}
	
	@ZenMethod
	public static void addRecipe(IItemStack input1,int amount1,IItemStack input2,int amount2, ILiquidStack fluidIn, boolean allowSwap, IItemStack output, ILiquidStack fluidOut, int rfTick){
		MineTweakerAPI.apply(new addInputAction(TGMineTweakerHelper.toItemStackOreDict(input1),amount1,TGMineTweakerHelper.toItemStackOreDict(input2),amount2,fluidIn,allowSwap,output, fluidOut,rfTick));
	}
	
	@ZenMethod
	public static void removeRecipe(IItemStack output, ILiquidStack fluidOut){
		MineTweakerAPI.apply(new removeInputAction(output, fluidOut));
	}

**Examples:**

The stacksize of itemstacks for input is ignored, since stacksize is passed as seperate argument.
<minecraft:gunpowder>*5,2, ... results in stacksize 2

When adding recipes, null is not valid, pass a stacksize of 0 of any item.

    ChemLab.addRecipe(<minecraft:gunpowder>*5,2,<minecraft:planks>*3,1,<liquid:lava>*250,false,<minecraft:coal>*7,<liquid:water>*1000,17);
    
    //pass dirt with stacksize of 0 (not the stacksize, but the amount parameter afterwards) to indicate no input, the output itemstack can be null
    ChemLab.addRecipe(<minecraft:gunpowder>*5,2,<minecraft:dirt>,0,<liquid:lava>*250,false,null,<liquid:water>*1000,17);
    
    //liquid amount of 0 indicates no output
    ChemLab.addRecipe(<minecraft:redstone>*5,2,"logWood",1,<liquid:lava>*250,false,<minecraft:coal>*7,<liquid:water>*0,17);
    
    //remove all recipe(s) producing oil and no item
    ChemLab.removeRecipe(null,<liquid:oil>);
    
    //remove all recipe(s) producing water and no item
    ChemLab.removeRecipe(null,<liquid:water>);

    //remove all recipe(s) producing leather and no fluid
    ChemLab.removeRecipe(<minecraft:leather>,null);
   
# Fabricator
    @ZenClass("mods.techguns.Fabricator")
    public class FabricatorTweaker {
	
	@ZenMethod
	public static void removeRecipe(IItemStack output){
		MineTweakerAPI.apply(new removeInputAction(output));
	}
	
	@ZenMethod
	public static void addRecipe(IItemStack input,int amount,IItemStack wire,int amount_wire, IItemStack powder, int amount_powder, IItemStack plate, int amount_plate, IItemStack output){
	MineTweakerAPI.apply(new addInputAction(
	   TGMineTweakerHelper.toItemStackOreDict(input),amount,
	   TGMineTweakerHelper.toItemStackOreDict(wire), amount_wire,
	   TGMineTweakerHelper.toItemStackOreDict(powder), amount_powder,
	   TGMineTweakerHelper.toItemStackOreDict(plate), amount_plate,
	   output));
	}
    ...
    ... Every Combination of String and IItemStack for the 4 inputs ...

**Examples:**

    //stack size multipliers for inputs are ignored, only the passed amount counts, <minecraft:gunpowder>*5,1,... is stacksize 1
    Fabricator.addRecipe(<minecraft:gunpowder>*5,1, <minecraft:planks>*5,3, <minecraft:coal:0>,1, "logWood",2, <minecraft:diamond>*2);

    //causes a Warning in the log because redstone is used in a different slot.
    Fabricator.addRecipe("ingotGold",1, "itemGunpowder",3, <minecraft:coal:0>,1, "dustRedstone",2, <minecraft:diamond>*2);
    //remove rad emitter recipe
    Fabricator.removeRecipe(<Techguns:TechgunsAmmo:108>);
  
# Reaction Chamber

    @ZenClass("mods.techguns.ReactionChamber")
    public class ReactionChamberTweaker {

	@ZenMethod
	public static void addRecipe(IItemStack input,ILiquidStack fluid, IItemStack[] outputs, IItemStack beamFocus, int ticks, int requiredCompletion,
			int preferredIntensity, int intensityMargin, int liquidLevel, int liquidConsumption, float instability, String risk, int RFTick){
		MineTweakerAPI.apply(new addInputAction(TGMineTweakerHelper.toItemStackOreDict(input),fluid,outputs,
				beamFocus,ticks,requiredCompletion,preferredIntensity,intensityMargin,
				liquidLevel, liquidConsumption, instability, risk, RFTick));
	}
	
	@ZenMethod
	public static void addRecipe(String input,ILiquidStack fluid, IItemStack[] outputs, IItemStack beamFocus, int ticks, int requiredCompletion,
			int preferredIntensity, int intensityMargin, int liquidLevel, int liquidConsumption, float instability, String risk, int RFTick){
		MineTweakerAPI.apply(new addInputAction(TGMineTweakerHelper.toItemStackOreDict(input),fluid,outputs,
				beamFocus,ticks,requiredCompletion,preferredIntensity,intensityMargin,
				liquidLevel, liquidConsumption, instability, risk, RFTick));
	}
	
	@ZenMethod
	public static void addRecipe(IItemStack input,ILiquidStack fluid, IItemStack output, IItemStack beamFocus, int ticks, int requiredCompletion,
			int preferredIntensity, int intensityMargin, int liquidLevel, int liquidConsumption, float instability, String risk, int RFTick){
		MineTweakerAPI.apply(new addInputAction(TGMineTweakerHelper.toItemStackOreDict(input),fluid,new IItemStack[]{output},
				beamFocus,ticks,requiredCompletion,preferredIntensity,intensityMargin,
				liquidLevel, liquidConsumption, instability, risk, RFTick));
	}

	@ZenMethod
	public static void addRecipe(String input,ILiquidStack fluid, IItemStack output, IItemStack beamFocus, int ticks, int requiredCompletion,
			int preferredIntensity, int intensityMargin, int liquidLevel, int liquidConsumption, float instability, String risk, int RFTick){
		MineTweakerAPI.apply(new addInputAction(TGMineTweakerHelper.toItemStackOreDict(input),fluid,new IItemStack[]{output},
				beamFocus,ticks,requiredCompletion,preferredIntensity,intensityMargin,
				liquidLevel, liquidConsumption, instability, risk, RFTick));
	}

	@ZenMethod
	public static void removeRecipe(IItemStack input, ILiquidStack fluid){
		MineTweakerAPI.apply(new removeInputAction(TGMineTweakerHelper.toItemStackOreDict(input), fluid));
	}
	
	@ZenMethod
	public static void removeRecipe(String input, ILiquidStack fluid){
		MineTweakerAPI.apply(new removeInputAction(TGMineTweakerHelper.toItemStackOreDict(input), fluid));
	}

**Examples:**

    var outputs = [<minecraft:log>] as IItemStack[];
    ReactionChamber.addRecipe(<minecraft:planks>,<liquid:water>,outputs,<Techguns:TechgunsAmmo:98>,5, 3, 7, 2, 4, 1000,0.0, "BREAK_ITEM", 25000);
    
    ReactionChamber.removeRecipe(<minecraft:redstone_block>, <liquid:lava>);
    

# MORE DETAILS ON PARAMETERS COMING SOON

# Example File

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