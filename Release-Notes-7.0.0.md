Release Notes
=============

\*\* These release notes are a work in progress and not complete \*\*

7.0.0-beta
----------

### New Drive and Chest Models

The ME Drive and ME Chest have new models that include 3D models for the
inserted storage cells.

![](images/me_drives_chest.png)

Addons can customize the 3D model used for their cells as well.

### Migrated to Vanilla JSON Recipes

Recipes for AE2's machines are now defined using Vanilla recipe JSON files and
can be overridden using data packs.

In general, all JSON recipes use Vanilla's way of specifying inputs, which means
that both tags and items are supported.

Most recipe files can be found in the
[repository](https://github.com/AppliedEnergistics/Applied-Energistics-2/tree/master/src/main/resources/data/appliedenergistics2/recipes),
but since some of them are generated at build-time, we recommend to check out
the `data/appliedenergistics2/recipes` folder in the released jar files.

#### Inscriber Recipes

[Example: Calculation
Processor](https://github.com/AppliedEnergistics/Applied-Energistics-2/blob/master/src/main/resources/data/appliedenergistics2/recipes/inscriber/calculation_processor.json)

An inscriber recipe must specify the `mode`, a `result`, and at least the
`middle` input. The mode `press` will consume all inputs, while `inscribe` will
only consume the `middle` input. In addition to the `middle` input, an optional
`top` and `bottom` input can be specified. The inputs correspond to the slots in
the inscriber GUI.

#### Grindstone Recipes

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
