Release Notes 7.0.x
===================

\*\* These release notes are a work in progress and not complete \*\*

Compatibility
-------------

Minecraft Version: 1.15.2

Forge Version: 31.2.31

Improved Meteorites
-------------------

Meteorites can now generate in more environments and can handle rivers and
generate underwater:

![](images/meteorite_lake.jpg)

![](images/meteorite_underwater.jpg)

Meteorites have also been ported to use the standard Vanilla systems that are
also used for strongholds and other structures. This means that admins can now
find them using `/locate appliedenergistics2:meteorite`.

New Drive and Chest Models
--------------------------

The ME Drive and ME Chest have new models that include 3D models for the
inserted storage cells.

![](images/me_drives_chest.png)

Addons can customize the 3D model used for their cells as well.

Migrated to Vanilla JSON Recipes
--------------------------------

Recipes for AE2's machines are now defined using Vanilla recipe JSON files and
can be overridden using data packs.

In general, all JSON recipes use Vanilla's way of specifying inputs, which means
that both tags and items are supported.

Most recipe files can be found in the
[repository](https://github.com/AppliedEnergistics/Applied-Energistics-2/tree/master/src/main/resources/data/appliedenergistics2/recipes),
but since some of them are generated at build-time, we recommend to check out
the `data/appliedenergistics2/recipes` folder in the released jar files.

### Inscriber Recipes

[Example: Calculation
Processor](https://github.com/AppliedEnergistics/Applied-Energistics-2/blob/master/src/main/resources/data/appliedenergistics2/recipes/inscriber/calculation_processor.json)

An inscriber recipe must specify the `mode`, a `result`, and at least the
`middle` input. The mode `press` will consume all inputs, while `inscribe` will
only consume the `middle` input. In addition to the `middle` input, an optional
`top` and `bottom` input can be specified. The inputs correspond to the slots in
the inscriber GUI.

### Grindstone Recipes

[Example: Gold
Dust](https://github.com/AppliedEnergistics/Applied-Energistics-2/blob/master/src/main/resources/data/appliedenergistics2/recipes/grinder/gold_dust_ore.json)

A grindstone recipe **must** have a primary result, and **may** have zero or
more secondary results (i.e. for ore doubling), which are specified in the
`optional` property.

For each secondary output, the percentage chance can be set in the JSON file
using the `percentageChance` property. If it's missing, the ore doubling chance
set in AE's configuration file will be used instead.

The number of crank turns it takes to finish processing the recipe can be set
using the `turns` property.

Bug Fixes and Performance Enhancements
--------------------------------------

-   Changed internal implementation of energy grids to prevent very rarely
    occurring problems with QNBs causing crashes when they cut the grid
    connection while power is being extracted

-   Ensure that the inherent energy buffer of the Grid is always last when power
    is extracted to prevent unintended brownouts from occurring (if the internal
    buffer cannot fulfill an energy request, the network is immediately powered
    down)

-   Changed implementation of multiblocks to be more robust against unintended
    creation of two overlapping multiblocks

-   Fixed a fluid dupe bug that occurred when fluid interfaces were injecting
    partial fluid amounts into the network (i.e. into fluid formation planes)

-   Fixed identity annihilation planes not being able to correctly use silk
    touch. They now use a “virtual” silk touch tool and query the blocks loot
    table with it

-   Tiny TNT can now be ignited by flint & steel again

API Changes
-----------

### Semantic Versioning

We switched to using [semantic versioning](https://semver.org/) (semver) with 1.15 and onwards.
It is highly recommend to specify an upper bound for any mod depending on AE2. E.g. use `versionRange="[7.0.0,8.0.0)"` in your `mods.toml`.
Moving from to 7.y.z to 8.0.0 will be some sort of break. Either due to an API break on our side or a major minecraft update.
For the first case an upper bound allows to fail gracefull and display the player an error about the mods being incompatible instead of forcing them to deal with random crashes without obvious causes. An error further allows them to easily deal with it. For example they can decide to wait with updating AE2 until all dependencies are up to date.

Neverthless we will still adhere to a alpha -> beta -> release/stable cycle indicated by adding the respective identifier to a semver.
The guidelines in regards to alpha and beta version are as following:

* **alpha**: During this stage API breaks can still happen and should be expected. For new major version this can happen to anything and for minor ones to newly added features. This should be mostly used to evaluate changes, submit feedback, and allow us to apply it.

* **beta**: This stage can be considered stable. Breaking changes might still occur in case of no other option available, but should be kept to a minimum.

* **release**: Must be considered stable. Only bugfixes will happen. If these would enforce an API break, they will be postponed to a later version and not fixed now.

### Bootstrapping Changes

Forge will now initialize mods concurrently, which means access to the AE API
might also occur concurrently. To control the order in which AE addons interact
with the AE API, we have reintroduced the `AEAddon` concept.

In order for your mod to gain access to the AE API, you need to include a class
in your mod that satisfies the following:

-   It is annotated with the `AEAddon` annotation

-   It implements the `IAEAddon` interface

AE will then instantiate and call all of these classes at the end of AE’s common
setup callback. Please see the Javadoc of `AEAddon` and `IAEAddon` for more
details on this mechanism. AE guarantees that only one mod at a time will be
called to avoid synchronization issues.

### Flattened Item IDs

Due to the removal of item metadata, the centralized material and part items
have been removed and instead all items, materials and parts are now registered
as individual items.

### Conditional Block and Item Registration

Since Forge now encourages mods to always register their blocks and items
regardless of configuration settings, AE will always register all of its blocks
and items. Disabling specific functionality is now done via removal of recipes
using data packs.

### Cell Model Registry

Due to storage cells now having visible 3D models, you will need to register
your models with the AE API if you add new storage cells and want them to have a
specific look.

Given the AE API `api` , you can get access to the new cell registry using
`api.client().cells()`. For details on how to register your cell models, see the
Javadoc for the `registerModel` method in `ICellModelRegistry`.

We recommend that you use the existing cell models as a base for your own
models. They can be found in
`assets/appliedenergistics2/models/block/drive/cell/`, and if you only change
textures, we recommend using the same base model they all use.

The LED on the front of the storage cell will also be drawn automatically by the
Drive/Chest tile entity.

### Miscellaneous

-   Added `IClientHelper#addCellInformation` to gain access to the standard
    additional tooltip lines specific to storage cells (bytes used, etc.).

-   Added `ICraftingHelper` to make interacting with AE encoded patterns easier.

-   The recipe registries have been removed in favor of the Vanilla recipe JSON
    files (see above).

-   The ability to register item tags as valid ammo has been added to
    `IMatterCannonAmmoRegistry`.

Behind the Scenes
-----------------

-   Migrated from Travis to Github Actions, as well as Github Packages

-   New developer commands (enable in config)

    -   `/ae2 testmeteorites` lists the closest 10 meteorites, their properties,
        and a link to teleport to them. (This one takes a while)

    -   `/ae2 testoregen` will sample a large surrounding area for quartz and
        charged quartz ore and list the statistical distribution.

-   Introduced automated code formatting using
    [spotless](https://github.com/diffplug/spotless)
