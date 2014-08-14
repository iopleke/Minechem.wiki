---- Minecraft Crash Report ----
// Daisy, daisy...

Time: 14.08.14 09:51
Description: Initializing game

java.lang.ArrayIndexOutOfBoundsException: 1
	at minechem.block.BlockSimple.func_149651_a(BlockSimple.java:210)
	at net.minecraft.client.renderer.texture.TextureMap.func_110573_f(TextureMap.java:432)
	at net.minecraft.client.renderer.texture.TextureMap.<init>(TextureMap.java:85)
	at net.minecraft.client.Minecraft.func_71384_a(Minecraft.java:534)
	at net.minecraft.client.Minecraft.func_99999_d(Minecraft.java:867)
	at net.minecraft.client.main.Main.main(SourceFile:148)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(Unknown Source)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(Unknown Source)
	at java.lang.reflect.Method.invoke(Unknown Source)
	at net.minecraft.launchwrapper.Launch.launch(Launch.java:134)
	at net.minecraft.launchwrapper.Launch.main(Launch.java:28)


A detailed walkthrough of the error, its code path and all known details is as follows:
---------------------------------------------------------------------------------------

-- Head --
Stacktrace:
	at minechem.block.BlockSimple.func_149651_a(BlockSimple.java:210)
	at net.minecraft.client.renderer.texture.TextureMap.func_110573_f(TextureMap.java:432)
	at net.minecraft.client.renderer.texture.TextureMap.<init>(TextureMap.java:85)
	at net.minecraft.client.Minecraft.func_71384_a(Minecraft.java:534)

-- Initialization --
Details:
Stacktrace:
	at net.minecraft.client.Minecraft.func_99999_d(Minecraft.java:867)
	at net.minecraft.client.main.Main.main(SourceFile:148)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(Unknown Source)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(Unknown Source)
	at java.lang.reflect.Method.invoke(Unknown Source)
	at net.minecraft.launchwrapper.Launch.launch(Launch.java:134)
	at net.minecraft.launchwrapper.Launch.main(Launch.java:28)

-- System Details --
Details:
	Minecraft Version: 1.7.10
	Operating System: Windows 7 (amd64) version 6.1
	Java Version: 1.7.0_51, Oracle Corporation
	Java VM Version: Java HotSpot(TM) 64-Bit Server VM (mixed mode), Oracle Corporation
	Memory: 308432704 bytes (294 MB) / 878460928 bytes (837 MB) up to 4260102144 bytes (4062 MB)
	JVM Flags: 6 total; -XX:HeapDumpPath=MojangTricksIntelDriversForPerformance_javaw.exe_minecraft.exe.heapdump -Xmx4096M -XX:MaxPermSize=512M -XX:+UseParNewGC -XX:+UseConcMarkSweepGC -XX:+UseStringCache
	AABB Pool Size: 0 (0 bytes; 0 MB) allocated, 0 (0 bytes; 0 MB) used
	IntCache: cache: 0, tcache: 0, allocated: 0, tallocated: 0
	FML: MCP v9.05 FML v7.10.25.1205 Minecraft Forge 10.13.0.1205 Optifine OptiFine_1.7.10_HD_U_A4 170 mods loaded, 170 mods active
	mcp{9.05} [Minecraft Coder Pack] (minecraft.jar) Unloaded->Constructed->Pre-initialized
	FML{7.10.25.1205} [Forge Mod Loader] (forge-1.7.10-10.13.0.1205.jar) Unloaded->Constructed->Pre-initialized
	Forge{10.13.0.1205} [Minecraft Forge] (forge-1.7.10-10.13.0.1205.jar) Unloaded->Constructed->Pre-initialized
	AppliedEnergistics2-Core{rv0-stable-10} [AppliedEnergistics2 Core] (minecraft.jar) Unloaded->Constructed->Pre-initialized
	Aroma1997Core{1.0.2.7} [Aroma1997Core] (Aroma1997Core-1.7.10-1.0.2.7.jar) Unloaded->Constructed->Pre-initialized
	CodeChickenCore{1.0.3.23} [CodeChicken Core] (minecraft.jar) Unloaded->Constructed->Pre-initialized
	<CoFH ASM>{000} [CoFH ASM Data Initialization] (minecraft.jar) Unloaded->Constructed->Pre-initialized
	ImmibisMicroblocks{59.0.0} [Immibis's Microblocks] (immibis-microblocks-59.0.0.jar) Unloaded->Constructed->Pre-initialized
	Micdoodlecore{} [Micdoodle8 Core] (minecraft.jar) Unloaded->Constructed->Pre-initialized
	NotEnoughItems{1.0.3.41} [Not Enough Items] (NotEnoughItems-1.7.10-1.0.3.41-universal.jar) Unloaded->Constructed->Pre-initialized
	OpenEye{0.6} [OpenEye] (OpenEye-0.6-1.7.10.jar) Unloaded->Constructed->Pre-initialized
	RB-Core{0.0.0.1} [RotatableBlocks Core] (minecraft.jar) Unloaded->Constructed->Pre-initialized
	simplyjetpackscore{1.0} [Simply Jetpacks Coremod] (minecraft.jar) Unloaded->Constructed->Pre-initialized
	TConstruct-Preloader{0.1.1} [Tinkers Corestruct] (minecraft.jar) Unloaded->Constructed->Pre-initialized
	TubesCore{${version}} [Tubes Core] (minecraft.jar) Unloaded->Constructed->Pre-initialized
	OpenModsCore{@VERSION@} [OpenModsCore] (minecraft.jar) Unloaded->Constructed->Pre-initialized
	IC2{2.2.589-experimental} [IndustrialCraft 2] (industrialcraft-2-2.2.589-experimental.jar) Unloaded->Constructed->Pre-initialized
	AdvancedMachines{1.1.0} [IC2 Advanced Machines Addon] (AdvancedMachinesAS-1.7.10.jar) Unloaded->Constructed->Pre-initialized
	AdvancedSolarPanel{1.7.10-3.5.1} [Advanced Solar Panels] (AdvancedSolarPanel-1.7.10-3.5.1.jar) Unloaded->Constructed->Pre-initialized
	BuildCraft|Core{6.0.17} [BuildCraft] (buildcraft-6.0.17.jar) Unloaded->Constructed->Pre-initialized
	ComputerCraft{1.64pr4} [ComputerCraft] (ComputerCraft1.64pr4.jar) Unloaded->Constructed->Pre-initialized
	CoFHCore{1.7.10R3.0.0B2} [CoFH Core] (CoFHCore-[1.7.10]3.0.0B2-24.jar) Unloaded->Constructed->Pre-initialized
	EnderIO{2.0_beta} [Ender IO] (enderio-2.0_beta.156.jar) Unloaded->Constructed->Pre-initialized
	Baubles{1.0.1.4} [Baubles] (Baubles-1.7.10-1.0.1.4.jar) Unloaded->Constructed->Pre-initialized
	UniversalElectricity{@MAJOR@.@MINOR@.@REVIS@} [Universal Electricity] (universal-electricity-4.0.0.32-core.jar) Unloaded->Constructed->Pre-initialized
	ForgeMultipart{1.1.0.300} [Forge Multipart] (ForgeMultipart-1.7.10-1.1.0.300-universal.jar) Unloaded->Constructed->Pre-initialized
	ExtraUtilities{1.1.0g} [Extra Utilities] (extrautilities-1.1.0g.jar) Unloaded->Constructed->Pre-initialized
	Mantle{1.7.10-165.4bc3343} [Mantle] (Mantle_mc1.7.10_0.3.0.jar) Unloaded->Constructed->Pre-initialized
	Natura{2.2.0} [Natura] (natura-1.7.10-2.2.0-b1.jar) Unloaded->Constructed->Pre-initialized
	BiomesOPlenty{2.1.0} [Biomes O' Plenty] (BiomesOPlenty-1.7.10-2.1.0.963-universal.jar) Unloaded->Constructed->Pre-initialized
	Forestry{2.4.2.54} [Forestry for Minecraft] (forestry_1.7.10-2.4.2.54.jar) Unloaded->Constructed->Pre-initialized
	MetallurgyCore{4.0.3} [Metallurgy Core] (MetallurgyCore-1.7.10-4.0.3.11.jar) Unloaded->Constructed->Pre-initialized
	MineFactoryReloaded{1.7.10R2.8.0RC1} [MineFactory Reloaded] (MineFactoryReloaded-[1.7.10]2.8.0RC1-551.jar) Unloaded->Constructed->Pre-initialized
	BuildCraft|Energy{6.0.17} [BC Energy] (buildcraft-6.0.17.jar) Unloaded->Constructed->Pre-initialized
	BuildCraft|Builders{6.0.17} [BC Builders] (buildcraft-6.0.17.jar) Unloaded->Constructed->Pre-initialized
	BuildCraft|Factory{6.0.17} [BC Factory] (buildcraft-6.0.17.jar) Unloaded->Constructed->Pre-initialized
	Railcraft{9.2.1.0} [Railcraft] (Railcraft_1.7.10-9.2.1.0.jar) Unloaded->Constructed->Pre-initialized
	GalacticraftCore{3.0.0} [Galacticraft Core] (GalacticraftCore-BETA-1.7-3.0.0.155.jar) Unloaded->Constructed->Pre-initialized
	Mekanism{7.0.0} [Mekanism] (Mekanism-1.7.10-7.0.0.87.jar) Unloaded->Constructed->Pre-initialized
	ThermalFoundation{1.7.10R1.0.0B1} [Thermal Foundation] (ThermalFoundation-[1.7.10]1.0.0B1-4.jar) Unloaded->Constructed->Pre-initialized
	ThermalExpansion{1.7.10R4.0.0B2} [Thermal Expansion] (ThermalExpansion-[1.7.10]4.0.0B2-9.jar) Unloaded->Constructed->Pre-initialized
	appliedenergistics2{rv0-stable-10} [Applied Energistics 2] (appliedenergistics2-rv0-stable-10.jar) Unloaded->Constructed->Pre-initialized
	Aquaculture{1.2.3} [Aquaculture] (Aquaculture-1.7.10-1.2.5.8.jar) Unloaded->Constructed->Pre-initialized
	ArchimedesShips{1.7.10 v1.7.1} [Archimedes' Ships] (ArchimedesShips-1.7.1.jar) Unloaded->Constructed->Pre-initialized
	Aroma1997CoreHelper{1.0.2.7} [Aroma1997Core|Helper] (Aroma1997Core-1.7.10-1.0.2.7.jar) Unloaded->Constructed->Pre-initialized
	asielib{0.2.5} [asielib] (AsieLib-1.7-0.2.5.jar) Unloaded->Constructed->Pre-initialized
	Backpack{2.0.0} [Backpack] (backpack-2.0.0-1.7.x.jar) Unloaded->Constructed->Pre-initialized
	BiblioCraft{1.7.5} [BiblioCraft] (BiblioCraft[v1.7.5][MC1.7.10].jar) Unloaded->Constructed->Pre-initialized
	BiblioWoodsBoP{1.6} [BiblioWoods Biomes O'Plenty Edition] (BiblioWoods[BiomesOPlenty][v1.6].jar) Unloaded->Constructed->Pre-initialized
	BiblioWoodsForestry{1.4} [BiblioWoods Forestry Edition] (BiblioWoods[Forestry][v1.4].jar) Unloaded->Constructed->Pre-initialized
	BiblioWoodsNatura{1.2} [BiblioWoods Natura Edition] (BiblioWoods[Natura][v1.2].jar) Unloaded->Constructed->Pre-initialized
	BigReactors{0.4.0X1} [Big Reactors] (BigReactors-0.4.0X1.jar) Unloaded->Constructed->Pre-initialized
	Turbo{1.7.10} [Minecraft Turbo] (Turbo-1.7.10-1.1.0.jar) Unloaded->Constructed->Pre-initialized
	BioMaterials{1.7.2} [Bio Materials] (BioMaterials-1.7.10-4.0.0.jar) Unloaded->Constructed->Pre-initialized
	BuildCraft|Transport{6.0.17} [BC Transport] (buildcraft-6.0.17.jar) Unloaded->Constructed->Pre-initialized
	BuildCraft|Silicon{6.0.17} [BC Silicon] (buildcraft-6.0.17.jar) Unloaded->Constructed->Pre-initialized
	CarpentersBlocks{3.2.5} [Carpenter's Blocks] (Carpenter's Blocks v3.2.6 - MC 1.7.10.zip) Unloaded->Constructed->Pre-initialized
	chisel{1.5.6a} [Chisel] (Chisel-1.7.10-1.5.6a.jar) Unloaded->Constructed->Pre-initialized
	CompactSolars{4.4.37.314} [Compact Solar Arrays] (CompactSolars-1.7.10-4.4.37.314-universal.jar) Unloaded->Constructed->Pre-initialized
	CoroAI{v1.0} [CoroAI] (CoroUtil-1.0.jar) Unloaded->Constructed->Pre-initialized
	ExtendedRenderer{v1.0} [Extended Renderer] (CoroUtil-1.0.jar) Unloaded->Constructed->Pre-initialized
	ConfigMod{v1.0} [Extended Mod Config] (CoroUtil-1.0.jar) Unloaded->Constructed->Pre-initialized
	DragonMounts{r39} [Dragon Mounts] (dragonmount_r39_mc1.7.10.jar) Unloaded->Constructed->Pre-initialized
	eplus{1.7.10-3.0.0a2} [Enchanting Plus] (EnchantingPlus-1.7.10-3.0.0a2.jar) Unloaded->Constructed->Pre-initialized
	EnderStorage{1.4.5.19} [EnderStorage] (EnderStorage-1.7.10-1.4.5.19-universal.jar) Unloaded->Constructed->Pre-initialized
	EE3{0.2.295} [Equivalent Exchange 3] (EquivalentExchange3-1.7.10-0.2.295.jar) Unloaded->Constructed->Pre-initialized
	Waila{1.5.3} [Waila] (Waila-1.5.3_1.7.10.jar) Unloaded->Constructed->Pre-initialized
	extracells{2.1.6} [ExtraCells] (ExtraCells-2.1.6.jar) Unloaded->Constructed->Pre-initialized
	TConstruct{1.6.0d37} [Tinkers' Construct] (TConstruct-1.7.10-1.6.0.build258.jar) Unloaded->Constructed->Pre-initialized
	Metallurgy{4.0.4} [Metallurgy 4] (Metallurgy-1.7.10-4.0.4.43.jar) Unloaded->Constructed->Pre-initialized
	ExtraTiC{0.8.4} [ExtraTiC] (ExtraTiC-1.7.10-1.0.3.jar) Unloaded->Constructed->Pre-initialized
	factorization.notify{1.0} [Factorization Notification System] (Factorization-1.7.10-0.8.87.1.jar) Unloaded->Constructed->Pre-initialized
	factorization{1.7.10-0.8.87.1} [Factorization] (Factorization-1.7.10-0.8.87.1.jar) Unloaded->Constructed->Pre-initialized
	factorization.misc{1.7.10-0.8.87.1} [Factorization Miscellaneous Nonsense] (Factorization-1.7.10-0.8.87.1.jar) Unloaded->Constructed->Pre-initialized
	flansmod{4.5.1} [Flan's Mod] (Flans Mod-1.7.10-4.5.1.jar) Unloaded->Constructed->Pre-initialized
	Steamcraft{0.25.2} [Flaxbeard's Steam Power] (FlaxbeardsSteamPower-1.7.10-0.25.2.jar) Unloaded->Constructed->Pre-initialized
	fossil{1.7.10 Build 6.3b} [Fossils and Archeology Revival] (Fossils_Archeology_Revival-1.7.10_Build-6.3b.jar) Unloaded->Constructed->Pre-initialized
	GalacticraftMars{3.0.0} [Galacticraft Planets] (Galacticraft-Planets-BETA-1.7-3.0.0.155.jar) Unloaded->Constructed->Pre-initialized
	GraviSuite{1.7.10-2.0.1} [Graviation Suite] (GraviSuite-1.7.10-2.0.1.jar) Unloaded->Constructed->Pre-initialized
	Growthcraft{2.1.0a} [Growthcraft] (growthcraft-core-1.7.10-2.1.0a.jar) Unloaded->Constructed->Pre-initialized
	Growthcraft|Cellar{2.1.0a} [Growthcraft Cellar] (growthcraft-cellar-1.7.10-2.1.0a.jar) Unloaded->Constructed->Pre-initialized
	Growthcraft|Apples{2.1.0} [Growthcraft Apples] (growthcraft-apples-1.7.10-2.1.0.jar) Unloaded->Constructed->Pre-initialized
	Growthcraft|Bamboo{2.1.0} [Growthcraft Bamboo] (growthcraft-bamboo-1.7.10-2.1.0.jar) Unloaded->Constructed->Pre-initialized
	Growthcraft|Bees{2.1.0} [Growthcraft Bees] (growthcraft-bees-1.7.10-2.1.0.jar) Unloaded->Constructed->Pre-initialized
	Growthcraft|Fishtrap{2.1.0a} [Growthcraft Fishtrap] (growthcraft-fishtrap-1.7.10-2.1.0a.jar) Unloaded->Constructed->Pre-initialized
	Growthcraft|Grapes{2.1.0} [Growthcraft Grapes] (growthcraft-grapes-1.7.10-2.1.0.jar) Unloaded->Constructed->Pre-initialized
	Growthcraft|Hops{2.1.0} [Growthcraft Hops] (growthcraft-hops-1.7.10-2.1.0.jar) Unloaded->Constructed->Pre-initialized
	Growthcraft|Rice{2.1.0a} [Growthcraft Rice] (growthcraft-rice-1.7.10-2.1.0a.jar) Unloaded->Constructed->Pre-initialized
	ImmibisCore{59.0.1} [Immibis Core] (immibis-core-59.0.1.jar) Unloaded->Constructed->Pre-initialized
	inventorytweaks{1.58-147-645ca10} [Inventory Tweaks] (InventoryTweaks-1.58-147.jar) Unloaded->Constructed->Pre-initialized
	IronChest{6.0.49.733} [Iron Chest] (ironchest-1.7.10-6.0.49.733-universal.jar) Unloaded->Constructed->Pre-initialized
	JABBA{1.1.4} [JABBA] (Jabba-1.1.4_1.7.10.jar) Unloaded->Constructed->Pre-initialized
	journeymap{4.0.4} [JourneyMap] (JourneyMap4.0.4_Unlimited_MC1.7.10.jar) Unloaded->Constructed->Pre-initialized
	LunatriusCore{1.1.2.11} [LunatriusCore] (LunatriusCore-1.7.10-1.1.2.11-universal.jar) Unloaded->Constructed->Pre-initialized
	MekanismGenerators{7.0.0} [MekanismGenerators] (MekanismGenerators-1.7.10-7.0.0.87.jar) Unloaded->Constructed->Pre-initialized
	MekanismTools{7.0.0} [MekanismTools] (MekanismTools-1.7.10-7.0.0.87.jar) Unloaded->Constructed->Pre-initialized
	minechem{5.05.31} [MineChem] (MineChem-5.0.5.31.jar) Unloaded->Constructed->Pre-initialized
	MineFactoryReloaded|CompatAppliedEnergistics{1.7.10R2.8.0RC1} [MFR Compat: Applied Energistics] (MineFactoryReloaded-[1.7.10]2.8.0RC1-551.jar) Unloaded->Constructed->Pre-initialized
	MineFactoryReloaded|CompatAtum{1.7.10R2.8.0RC1} [MFR Compat: Atum] (MineFactoryReloaded-[1.7.10]2.8.0RC1-551.jar) Unloaded->Constructed->Pre-initialized
	MineFactoryReloaded|CompatBackTools{1.7.10R2.8.0RC1} [MFR Compat: BackTools] (MineFactoryReloaded-[1.7.10]2.8.0RC1-551.jar) Unloaded->Constructed->Pre-initialized
	MineFactoryReloaded|CompatBuildCraft{1.7.10R2.8.0RC1} [MFR Compat: BuildCraft] (MineFactoryReloaded-[1.7.10]2.8.0RC1-551.jar) Unloaded->Constructed->Pre-initialized
	MineFactoryReloaded|CompatChococraft{1.7.10R2.8.0RC1} [MFR Compat: Chococraft] (MineFactoryReloaded-[1.7.10]2.8.0RC1-551.jar) Unloaded->Constructed->Pre-initialized
	MineFactoryReloaded|CompatExtraBiomes{1.7.10R2.8.0RC1} [MFR Compat: ExtraBiomes] (MineFactoryReloaded-[1.7.10]2.8.0RC1-551.jar) Unloaded->Constructed->Pre-initialized
	MineFactoryReloaded|CompatForestry{1.7.10R2.8.0RC1} [MFR Compat: Forestry] (MineFactoryReloaded-[1.7.10]2.8.0RC1-551.jar) Unloaded->Constructed->Pre-initialized
	MineFactoryReloaded|CompatForgeMicroblock{1.7.10R2.8.0RC1} [MFR Compat: ForgeMicroblock] (MineFactoryReloaded-[1.7.10]2.8.0RC1-551.jar) Unloaded->Constructed->Pre-initialized
	MineFactoryReloaded|CompatIC2{1.7.10R2.8.0RC1} [MFR Compat: IC2] (MineFactoryReloaded-[1.7.10]2.8.0RC1-551.jar) Unloaded->Constructed->Pre-initialized
	MineFactoryReloaded|CompatMystcraft{1.7.10R2.8.0RC1} [MFR Compat: Mystcraft] (MineFactoryReloaded-[1.7.10]2.8.0RC1-551.jar) Unloaded->Constructed->Pre-initialized
	MineFactoryReloaded|CompatPams{1.7.10R2.8.0RC1} [MFR Compat: Pam's Mods] (MineFactoryReloaded-[1.7.10]2.8.0RC1-551.jar) Unloaded->Constructed->Pre-initialized
	ProjRed|Core{4.4.6.45} [ProjectRed] (ProjectRed-Base-1.7.10-4.4.6.45.jar) Unloaded->Constructed->Pre-initialized
	ProjRed|Exploration{4.4.6.45} [ProjectRed-Exploration] (ProjectRed-World-1.7.10-4.4.6.45.jar) Unloaded->Constructed->Pre-initialized
	MineFactoryReloaded|CompatProjRed{1.7.10R2.8.0RC1} [MFR Compat ProjectRed] (MineFactoryReloaded-[1.7.10]2.8.0RC1-551.jar) Unloaded->Constructed->Pre-initialized
	MineFactoryReloaded|CompatRailcraft{1.7.10R2.8.0RC1} [MFR Compat: Railcraft] (MineFactoryReloaded-[1.7.10]2.8.0RC1-551.jar) Unloaded->Constructed->Pre-initialized
	MineFactoryReloaded|CompatRP2{1.7.10R2.8.0RC1} [MFR Compat: RP2] (MineFactoryReloaded-[1.7.10]2.8.0RC1-551.jar) Unloaded->Constructed->Pre-initialized
	MineFactoryReloaded|CompatSufficientBiomes{1.7.10R2.8.0RC1} [MFR Compat: Sufficient Biomes] (MineFactoryReloaded-[1.7.10]2.8.0RC1-551.jar) Unloaded->Constructed->Pre-initialized
	MineFactoryReloaded|CompatThaumcraft{1.7.10R2.8.0RC1} [MFR Compat: Thaumcraft] (MineFactoryReloaded-[1.7.10]2.8.0RC1-551.jar) Unloaded->Constructed->Pre-initialized
	MineFactoryReloaded|CompatThermalExpansion{1.7.10R2.8.0RC1} [MFR Compat: Thermal Expansion] (MineFactoryReloaded-[1.7.10]2.8.0RC1-551.jar) Unloaded->Constructed->Pre-initialized
	TwilightForest{2.2.3} [The Twilight Forest] (twilightforest-1.7.2-2.2.3.jar) Unloaded->Constructed->Pre-initialized
	MineFactoryReloaded|CompatTwilightForest{1.7.10R2.8.0RC1} [MFR Compat: TwilightForest] (MineFactoryReloaded-[1.7.10]2.8.0RC1-551.jar) Unloaded->Constructed->Pre-initialized
	MineFactoryReloaded|CompatVanilla{1.7.10R2.8.0RC1} [MFR Compat: Vanilla] (MineFactoryReloaded-[1.7.10]2.8.0RC1-551.jar) Unloaded->Constructed->Pre-initialized
	modularpots{1.7.10.14} [Modular Flower Pots] (ModularPots-1.7.10.14.jar) Unloaded->Constructed->Pre-initialized
	NEIAddons{1.12.0.5} [NEI Addons] (neiaddons-mc1710-1.12.0.5.jar) Unloaded->Constructed->Pre-initialized
	NEIAddons|ExtraBees{1.12.0.5} [NEI Addons: Extra Bees] (neiaddons-mc1710-1.12.0.5.jar) Unloaded->Constructed->Pre-initialized
	NEIAddons|Forestry{1.12.0.5} [NEI Addons: Forestry] (neiaddons-mc1710-1.12.0.5.jar) Unloaded->Constructed->Pre-initialized
	NEIAddons|CraftingTables{1.12.0.5} [NEI Addons: Crafting Tables] (neiaddons-mc1710-1.12.0.5.jar) Unloaded->Constructed->Pre-initialized
	NEIAddons|ExNihilo{1.12.0.5} [NEI Addons: Ex Nihilo] (neiaddons-mc1710-1.12.0.5.jar) Unloaded->Constructed->Pre-initialized
	NEM-VersionChecker{0.1} [NEM Version Checker] (NEM-VersionChecker-1.7.10-1.0.jar) Unloaded->Constructed->Pre-initialized
	NetherOres{1.7.10R2.3.0RC2} [Nether Ores] (NetherOres-[1.7.10]2.3.0RC2-76.jar) Unloaded->Constructed->Pre-initialized
	OpenMods{0.6} [OpenMods] (OpenModsLib-1.7.10-0.6-snapshot-223.jar) Unloaded->Constructed->Pre-initialized
	ProjRed|Transmission{4.4.6.45} [ProjectRed-Transmission] (ProjectRed-Integration-1.7.10-4.4.6.45.jar) Unloaded->Constructed->Pre-initialized
	SGCraft{1.3.2} [Greg's SG Craft] (SGCraft-1.3.2-mc1.7.10.jar) Unloaded->Constructed->Pre-initialized
	OpenPeripheralCore{0.5.0} [OpenPeripheralCore] (OpenPeripheralCore-1.7.10-0.5.0-snapshot-141.jar) Unloaded->Constructed->Pre-initialized
	OpenPeripheral{0.2.0} [OpenPeripheralAddons] (OpenPeripheralAddons-1.7.10-0.2.0-snapshot-121.jar) Unloaded->Constructed->Pre-initialized
	OpenBlocks{1.3} [OpenBlocks] (OpenBlocks-1.7.10-1.3-snapshot-430.jar) Unloaded->Constructed->Pre-initialized
	OpenComponents{0.1.0.2} [OpenComponents] (OpenComponents-MC1.7.10-0.2.0.13-universal.jar) Unloaded->Constructed->Pre-initialized
	OpenComputers|Core{1.0.0} [OpenComputers (Core)] (OpenComputers-MC1.7.10-1.3.2.34-universal.jar) Unloaded->Constructed->Pre-initialized
	OpenComputers{1.3.2.34} [OpenComputers] (OpenComputers-MC1.7.10-1.3.2.34-universal.jar) Unloaded->Constructed->Pre-initialized
	desertcraft{1.7.2b} [Pam's DesertCraft] (Pam's DesertCraft 1.7.10a.zip) Unloaded->Constructed->Pre-initialized
	getalltheseeds{1.7.2a} [Pam's Get all the Seeds!] (Pam's Get all the Seeds 1.7.2a.zip) Unloaded->Constructed->Pre-initialized
	harvestcraft{1.7.2d} [Pam's HarvestCraft] (Pam's HarvestCraft 1.7.10a.zip) Unloaded->Constructed->Pre-initialized
	mobdropcrops{1.7.2a} [Pam's Mob Drop Crops] (Pam's Mob Drop Crops 1.7.10a.zip) Unloaded->Constructed->Pre-initialized
	randomplants{1.7.2a} [Pam's RandomPlants] (Pam's Random Pants 1.7.2a.zip) Unloaded->Constructed->Pre-initialized
	simplerecipes{1.7.2a} [Pam's Simple Recipes] (Pam's Simple Recipes 1.7.2a.zip) Unloaded->Constructed->Pre-initialized
	temperateplants{1.7.2b} [Pam's Temperate Plants] (Pam's Temperate Plants 1.7.2b.zip) Unloaded->Constructed->Pre-initialized
	weeeflowers{1.7.2b} [Pam's Weee! Flowers] (Pam's WeeeFlowers 1.7.2b.zip) Unloaded->Constructed->Pre-initialized
	PowerConverters{1.7.10-3.0.0.24} [Power Converters] (PowerConverters-1.7.10-3.0.0.24.jar) Unloaded->Constructed->Pre-initialized
	ProjRed|Transportation{4.4.6.45} [ProjectRed-Transportation] (ProjectRed-Mechanical_beta-1.7.10-4.4.6.45.jar) Unloaded->Constructed->Pre-initialized
	ProjRed|Compatibility{4.4.6.45} [ProjectRed-Compatibility] (ProjectRed-Compat-1.7.10-4.4.6.45.jar) Unloaded->Constructed->Pre-initialized
	ProjRed|Integration{4.4.6.45} [ProjectRed-Integration] (ProjectRed-Integration-1.7.10-4.4.6.45.jar) Unloaded->Constructed->Pre-initialized
	ProjRed|Illumination{4.4.6.45} [ProjectRed-Illumination] (ProjectRed-Lighting-1.7.10-4.4.6.45.jar) Unloaded->Constructed->Pre-initialized
	ProjRed|Expansion{4.4.6.45} [ProjectRed-Expansion] (ProjectRed-Mechanical_beta-1.7.10-4.4.6.45.jar) Unloaded->Constructed->Pre-initialized
	quickhotbar{1.01} [Quick Hotbar] (quickhotbar_1710_1.01.jar) Unloaded->Constructed->Pre-initialized
	RedstoneArsenal{1.7.10R1.0.1B2} [Redstone Arsenal] (RedstoneArsenal-[1.7.10]1.0.1B2-6.jar) Unloaded->Constructed->Pre-initialized
	ResonantEngine{@MAJOR@.@MINOR@.@REVIS@} [Resonant Engine] (resonant-engine-2.0.0.57-core.jar) Unloaded->Constructed->Pre-initialized
	RotatableBlocks{172-build-7} [Rotatable Blocks] (rotateableblocks-17x-build-7.jar) Unloaded->Constructed->Pre-initialized
	RPGAdvMod{1.0.0} [RPGAdvMod] (RPGAdvMod-1.0.0_1.7.10.jar) Unloaded->Constructed->Pre-initialized
	Schematica{1.7.1.88} [Schematica] (Schematica-1.7.10-1.7.1.88-universal.jar) Unloaded->Constructed->Pre-initialized
	secretroomsmod{@VERSION@} [The SecretRoomsMod] (secretroomsmod-1.7.10-4.7.1.371.jar) Unloaded->Constructed->Pre-initialized
	simplyjetpacks{1.0.1} [Simply Jetpacks] (SimplyJetpacks-MC1.7.10-1.0.1.jar) Unloaded->Constructed->Pre-initialized
	punt{1.7.2-0.1.0-11.0} [Punt] (smallboats-1.7.2-0.11.0.jar) Unloaded->Constructed->Pre-initialized
	smallboats{1.7.2-0.1.0-11.0} [Small Boats: Base] (smallboats-1.7.2-0.11.0.jar) Unloaded->Constructed->Pre-initialized
	statues{2.1.3} [Statues] (statues-1.7.10-2.1.3.jar) Unloaded->Constructed->Pre-initialized
	StevesCarts{2.0.0.b16} [Steve's Carts 2] (StevesCarts2.0.0.b16.jar) Unloaded->Constructed->Pre-initialized
	StevesFactoryManager{A90} [Steve's Factory Manager] (StevesFactoryManagerA90.jar) Unloaded->Constructed->Pre-initialized
	TiCTooltips{1.1.8a} [TiC Tooltips] (TiC-Tooltips-mc1.7.10-1.1.8a.jar) Unloaded->Constructed->Pre-initialized
	Tubes{2.0.4} [Tubes] (Tubes-1.7.10-2.0.4.jar) Unloaded->Constructed->Pre-initialized
	WailaHarvestability{1.0.4} [Waila Harvestability] (WailaHarvestability-mc1.7.x-1.0.4.jar) Unloaded->Constructed->Pre-initialized
	weaponmod{1.7.2 v1.14.2} [Balkon's WeaponMod] (weaponmod-1.14.2.jar) Unloaded->Constructed->Pre-initialized
	weather2{v2.3.5} [weather2] (Weather-2.3.5.jar) Unloaded->Constructed->Pre-initialized
	McMultipart{1.1.0.300} [Minecraft Multipart Plugin] (ForgeMultipart-1.7.10-1.1.0.300-universal.jar) Unloaded->Constructed->Pre-initialized
	ForgeMicroblock{1.1.0.300} [Forge Microblocks] (ForgeMultipart-1.7.10-1.1.0.300-universal.jar) Unloaded->Constructed->Pre-initialized
	Mantle Environment: DO NOT REPORT THIS CRASH! Unsupported mods in environment: optifine
	AE2 Version: stable rv0-stable-10 for Forge 10.13.0.1152
	TConstruct Environment: Environment healthy.
	Launched Version: 1.7.10-Forge10.13.0.1205
	LWJGL: 2.9.1
	OpenGL: AMD Radeon HD 5800 Series GL version 4.4.12967 Compatibility Profile Context 14.200.1004.0, ATI Technologies Inc.
	GL Caps: Using GL 1.3 multitexturing.
Using framebuffer objects because OpenGL 3.0 is supported and separate blending is supported.
Anisotropic filtering is supported and maximum anisotropy is 16.
Shaders are available because OpenGL 2.1 is supported.

	Is Modded: Definitely; Client brand changed to 'fml,forge'
	Type: Client (map_client.txt)
	Resource Packs: [BDcraft Sounds Pack.zip, BDcraft Musics Pack.zip, Sphax PureBDcraft  64x MC17.zip]
	Current Language: Deutsch (Deutschland)
	Profiler Position: N/A (disabled)
	Vec3 Pool Size: 0 (0 bytes; 0 MB) allocated, 0 (0 bytes; 0 MB) used
	Anisotropic Filtering: Off (1)