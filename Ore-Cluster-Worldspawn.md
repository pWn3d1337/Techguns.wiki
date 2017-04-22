# Ore Clusters
To get Ore clusters spawn in your world you need to use COFH core world spawning.
Place a new file into '/config/cofh/world' folder and name it anyway you want (end with .json) and paste the following code, you can disable clusters of ores you don't have or change the rarity. If you have a cluster enabled but don't have the ore, they will have black color and provide cobblestone, no crash will happen.

Since 1.2_Alphatest3 version you can define custom ore clusters through minetweaker. [Wiki Page](https://github.com/pWn3d1337/Techguns/wiki/Minetweaker-Support#custom-ore-clusters)

## Copy this code in TechgunsOreClusters.json and save it to _your_minecraft_folder_/config/cofh/world/TechgunsOreClusters.json
	{
		"ironcluster": {
			"template": "uniform",
			"block": {"name": "Techguns:oreCluster", "metadata": 0},
			"clusterSize": 12,
			"numClusters": 1,
			"chunkChance": 8,
			"minHeight": 10,
			"maxHeight": 64,
			"retrogen": "true",
			"biomeRestriction": "none",
			"biomes": [
				"all"
			],
			"dimensionRestriction": "blacklist",
			"dimensions": [
				-1,
				1
			]
		},
		"goldcluster": {
			"template": "uniform",
			"block": {"name": "Techguns:oreCluster", "metadata": 1},
			"clusterSize": 8,
			"numClusters": 1,
			"chunkChance": 16,
			"minHeight": 5,
			"maxHeight": 32,
			"retrogen": "true",
			"biomeRestriction": "none",
			"biomes": [
				"all"
			],
			"dimensionRestriction": "blacklist",
			"dimensions": [
				-1,
				1
			]
		},
		"redstonecluster": {
			"template": "uniform",
			"block": {"name": "Techguns:oreCluster", "metadata": 2},
			"clusterSize": 12,
			"numClusters": 1,
			"chunkChance": 12,
			"minHeight": 5,
			"maxHeight": 32,
			"retrogen": "true",
			"biomeRestriction": "none",
			"biomes": [
				"all"
			],
			"dimensionRestriction": "blacklist",
			"dimensions": [
				-1,
				1
			]
		},
		"coalcluster": {
			"template": "uniform",
			"block": {"name": "Techguns:oreCluster", "metadata": 3},
			"clusterSize": 16,
			"numClusters": 1,
			"chunkChance": 8,
			"minHeight": 30,
			"maxHeight": 64,
			"retrogen": "true",
			"biomeRestriction": "none",
			"biomes": [
				"all"
			],
			"dimensionRestriction": "blacklist",
			"dimensions": [
				-1,
				1
			]
		},
		"lapiscluster": {
			"template": "uniform",
			"block": {"name": "Techguns:oreCluster", "metadata": 4},
			"clusterSize": 12,
			"numClusters": 1,
			"chunkChance": 16,
			"minHeight": 10,
			"maxHeight": 48,
			"retrogen": "true",
			"biomeRestriction": "none",
			"biomes": [
				"all"
			],
			"dimensionRestriction": "blacklist",
			"dimensions": [
				-1,
				1
			]
		},
		"diamondcluster": {
			"template": "uniform",
			"block": {"name": "Techguns:oreCluster", "metadata": 5},
			"clusterSize": 8,
			"numClusters": 1,
			"chunkChance": 32,
			"minHeight": 5,
			"maxHeight": 24,
			"retrogen": "true",
			"biomeRestriction": "none",
			"biomes": [
				"all"
			],
			"dimensionRestriction": "blacklist",
			"dimensions": [
				-1,
				1
			]
		},
		"emeraldcluster": {
			"template": "uniform",
			"block": {"name": "Techguns:oreCluster", "metadata": 6},
			"clusterSize": 8,
			"numClusters": 1,
			"chunkChance": 32,
			"minHeight": 5,
			"maxHeight": 24,
			"retrogen": "true",
			"biomeRestriction": "none",
			"biomes": [
				"all"
			],
			"dimensionRestriction": "blacklist",
			"dimensions": [
				-1,
				1
			]
		},
		"coppercluster": {
			"template": "uniform",
			"block": {"name": "Techguns:oreCluster", "metadata": 7},
			"clusterSize": 12,
			"numClusters": 1,
			"chunkChance": 8,
			"minHeight": 10,
			"maxHeight": 64,
			"retrogen": "true",
			"enabled": "true",
			"biomeRestriction": "none",
			"biomes": [
				"all"
			],
			"dimensionRestriction": "blacklist",
			"dimensions": [
				-1,
				1
			]
		},
		"tincluster": {
			"template": "uniform",
			"block": {"name": "Techguns:oreCluster", "metadata": 8},
			"clusterSize": 12,
			"numClusters": 1,
			"chunkChance": 8,
			"minHeight": 10,
			"maxHeight": 64,
			"retrogen": "true",
			"enabled": "true",
			"biomeRestriction": "none",
			"biomes": [
				"all"
			],
			"dimensionRestriction": "blacklist",
			"dimensions": [
				-1,
				1
			]
		},
		"leadcluster": {
			"template": "uniform",
			"block": {"name": "Techguns:oreCluster", "metadata": 9},
			"clusterSize": 12,
			"numClusters": 1,
			"chunkChance": 12,
			"minHeight": 10,
			"maxHeight": 48,
			"retrogen": "true",
			"enabled": "true",
			"biomeRestriction": "none",
			"biomes": [
				"all"
			],
			"dimensionRestriction": "blacklist",
			"dimensions": [
				-1,
				1
			]
		},
		"osmiumcluster": {
			"template": "uniform",
			"block": {"name": "Techguns:oreCluster", "metadata": 10},
			"clusterSize": 12,
			"numClusters": 1,
			"chunkChance": 12,
			"minHeight": 10,
			"maxHeight": 48,
			"retrogen": "true",
			"enabled": "true",
			"biomeRestriction": "none",
			"biomes": [
				"all"
			],
			"dimensionRestriction": "blacklist",
			"dimensions": [
				-1,
				1
			]
		},
		"nickelcluster": {
			"template": "uniform",
			"block": {"name": "Techguns:oreCluster", "metadata": 11},
			"clusterSize": 8,
			"numClusters": 1,
			"chunkChance": 16,
			"minHeight": 10,
			"maxHeight": 48,
			"retrogen": "true",
			"enabled": "true",
			"biomeRestriction": "none",
			"biomes": [
				"all"
			],
			"dimensionRestriction": "blacklist",
			"dimensions": [
				-1,
				1
			]
		},
		"silvercluster": {
			"template": "uniform",
			"block": {"name": "Techguns:oreCluster", "metadata": 12},
			"clusterSize": 8,
			"numClusters": 1,
			"chunkChance": 16,
			"minHeight": 5,
			"maxHeight": 32,
			"retrogen": "true",
			"enabled": "true",
			"biomeRestriction": "none",
			"biomes": [
				"all"
			],
			"dimensionRestriction": "blacklist",
			"dimensions": [
				-1,
				1
			]
		},
		"aluminiumcluster": {
			"template": "uniform",
			"block": {"name": "Techguns:oreCluster", "metadata": 13},
			"clusterSize": 8,
			"numClusters": 1,
			"chunkChance": 16,
			"minHeight": 10,
			"maxHeight": 48,
			"retrogen": "true",
			"enabled": "true",
			"biomeRestriction": "none",
			"biomes": [
				"all"
			],
			"dimensionRestriction": "blacklist",
			"dimensions": [
				-1,
				1
			]
		},
		"platinumcluster": {
			"template": "uniform",
			"block": {"name": "Techguns:oreCluster", "metadata": 14},
			"clusterSize": 8,
			"numClusters": 1,
			"chunkChance": 32,
			"minHeight": 5,
			"maxHeight": 24,
			"retrogen": "true",
			"enabled": "true",
			"biomeRestriction": "none",
			"biomes": [
				"all"
			],
			"dimensionRestriction": "blacklist",
			"dimensions": [
				-1,
				1
			]
		},
		"uraniumcluster": {
			"template": "uniform",
			"block": {"name": "Techguns:oreCluster", "metadata": 15},
			"clusterSize": 8,
			"numClusters": 1,
			"chunkChance": 32,
			"minHeight": 5,
			"maxHeight": 24,
			"retrogen": "true",
			"enabled": "true",
			"biomeRestriction": "none",
			"biomes": [
				"all"
			],
			"dimensionRestriction": "blacklist",
			"dimensions": [
				-1,
				1
			]
		},
		"netherquartzcluster": {
			"template": "uniform",
			"block": {"name": "Techguns:oreCluster2", "metadata": 0},
			"material": "minecraft:netherrack",
			"clusterSize": 16,
			"numClusters": 2,
			"chunkChance": 4,
			"minHeight": 4,
			"maxHeight": 96,
			"retrogen": "true",
			"biomeRestriction": "whitelist",
			"biomes": [
				{"type": "dictionary", "entry": "NETHER"}
			],
			"dimensionRestriction": "none",
			"dimensions": []
		},
		"titaniumcluster": {
			"template": "uniform",
			"block": {"name": "Techguns:oreCluster2", "metadata": 1},
			"clusterSize": 8,
			"numClusters": 1,
			"chunkChance": 32,
			"minHeight": 5,
			"maxHeight": 24,
			"retrogen": "true",
			"enabled": "true",
			"biomeRestriction": "none",
			"biomes": [
				"all"
			],
			"dimensionRestriction": "blacklist",
			"dimensions": [
				-1,
				1
			]
		},
		"certusquartzcluster": {
			"template": "uniform",
			"block": {"name": "Techguns:oreCluster2", "metadata": 2},
			"clusterSize": 12,
			"numClusters": 1,
			"chunkChance": 32,
			"minHeight": 4,
			"maxHeight": 32,
			"retrogen": "true",
			"enabled": "true",
			"biomeRestriction": "none",
			"biomes": [
				"all"
			],
			"dimensionRestriction": "blacklist",
			"dimensions": [
				-1,
				1
			]
		}
	}