## Initial Set-up

1. Navigate to the [Craftdomizer mod page](https://www.raftmodding.com/mods/craftdomizer).
2. Open the HyTekModLoader Launcher, click on the Mods Folder button (above the Mod Creator button).
[[images/HyTeKModLoaderLauncher_ClickModFolder.png]]
3. Navigate into the `ModData` folder and create a folder called `Craftdomizer`.
[[images/ModRaftLoaderCraftdomizerFolderLocation.png]]
4. Navigate to the [Craftdomizer GitHub page](https://raftdomizer.github.io/craftdomizer/).
[[images/CraftdomizerGitHubPages.png]]
5. Click the `Generate Preview` button.
6. Click the `Save Override` button and save the file `CraftingMenuOverride.json` inside the `ModData/Craftdomizer` folder
7. Open the HyTekModLoader Launcher and click the `Play` button below the `Welcome! RaftModLoader...` banner.
8. In the `Raft Mod Loader` menu, select `Mod Manager` (above the `Servers` option).
9.  Press the plug icon associated to the `Craftdomizer` mod.
10. (Recommended) Start a new game on a difficulty of your choice.
11. Have fun :D!
12. (Optional) Review the F.A.Q. question for any open questions.

## Who is this mod for?
TBD

## Who is this mod not for?
TBD

## F.A.Q.

**Question**
- ...Why?

**Answer**
- I have been an avid fan of games that randomize or shuffle items for some time now. Raft felt like a good candiate for this and over a 2-3 month period I built out a mod that in some capacity supports randomization

**Question**
- How does it work?

**Answer**
- Most items that are avaliable for randomization are split up into [tiers](https://github.com/Raftdomizer/craftdomizer/blob/main/src/data/IngredientTier.json). Tier 0 includes the floatsam full house. Plank, plastic, palm leaf, scrap and stone. These are items that can mostly gathered by hand. Items that would normally be crafted from these base components or used to create something that can then gather something else are consider tier 1. So that would include rope, empty cup, plastic hook and more. Things that can be gathered from the plasitc hook are consider tier 2. So the goal is gather, craft something from the gather thing, make a new thing that can make or process another item and each interation increases it by a tier. The only exception is storyline items which are automatically considered one tier higher. The baseline cost of each substitute component is found in the []./src/data/RandomizedIngredientsBaseCost.json](https://github.com/Raftdomizer/craftdomizer/blob/main/src/data/RandomizedIngredientsBaseCost.json) file and multiplied bya random value between .5 and 1.25. So for example, if plank was replaced as a compnent, it could be as low as 2 or as high as 6.

**Question**
- How throughly has this been tested?

**Answer**
- I have played 2 files up to radio tower and encountered one hiccup. I do admit that alot is going on here so if you encounter what you believe is an issue


**Question**
- Why do I have to visit a website to generate a file to use with the mod? Why can't I just set it up in game with the mod.

**Answer**
- My experience with C# is limited and I am somewhat familiar with frontend development, React in this case. . In the future, I would like to integrate the random/shuffle options inside of the mod but my experience with Raft modding is limited and building a UI for it inside the mod less so. In favor of expediency , I opted to go with the website handling the randomization and the mod handling the loading of the options. Also having a custom file was inspired by Archipelago.gg via its yaml process.

**Question**
- Is this mod not just a crafting menu adjusted?

**Answer**
- That is a fair assetment of what this mod does. Limited randomization is a convience albeit a nice one. I say limited due to the nature of the tier system implementation. For example you won't discover an early engine. However its possible that you may end up with an early net catcher. This mod does open up the oppertunity for players to adjust the vanilla crafting menu as well. Crafting Menu components could be set as high as the user likes or essentially free by modifing the `CraftingMenuOverride.json` file. In a way it creates a plando light aspect in respect to how much it cost to craft something.

**Question**
- Why are flowers, flower seeds, fish and growable crops considered their own individual toggle?

**Answer**
- With each additional toggle added, the complexity, length of gameplay and dependency on small and large island. With these consideraitons in mind, opted in seem the most appropriate. To that point, Dirt is not an opt in. The reasoning for this is that by the point you are in the file where players are gathering dirt, dirt should mostly be a non-issue (pending what gets shuffled of course). In a future state, I would like to ultimately leave it up to the player what components they want to opt into but maintain a recommendation for a baseline.

**Question**
- Why is Decoration portion of the menu not part of the 1.0 release?

**Answer**
- Decorations are...complicated. The more the onion hydra was peeled back, the more layers and heads appeared. Ultimately I think it should be optional due to the existance of Decorations Packages which will take time to implement. My goal is that 1.1 will include these additions. For the time being, my apologies for not having them as the initial release.
