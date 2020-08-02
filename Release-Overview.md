Versions
========

We follow [semantic versioning](https://semver.org/) from 1.15 and onwards. The details are mostly important for addons and their developers.
For general use we provide a simple overview to help to decide which versions should be used by players

Stable Releases `x.y.z`
-----------------------

Any version using this schema can be considered to be stable and ready to be used by a wide audience. E.g. ready to be used in popular modpacks.

For addons this means there will be no API breaks within the same `x.y` release.
Between `7.0` and `7.1` new features might be added for players. For addons it can result in new API features in a backwards compatible way as long as these do not result in a break.
Patch releases like `7.0.z` will only receive bugfixes.

Beta Releases `x.y.z-beta.?`
----------------------------

This is a version, which can be used for players wanting to look at the cutting edge version and also provide feedback about bugs, new features, balancing, or similar.

It might be fine to use in smaller or personal modpacks. However it should not be used for popular ones, when expecting a mostly bugfree experience.

This should be mostly stable release in terms of features and API, but it can still see new features during the development as well as hopefully very rarely API breaks.

Alpha Releases `x.y.z-alpha.?`
-----------------------------

**Use at your own risk. Will eat your saves.**

These are bleeding edge development releases. They will contain bugs, we might have to change something which will require a new save or corrupt an existing save. Be warned. This should only be used if the main purpose is to report bugs, test new features or evaluate API changes for future addon releases.

