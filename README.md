# mod-tofu-no-crafting-cd

Removes the daily and multi-day waits on profession crafts such as transmutes and specialty cloth, which only slow down a small server.

<!-- screenshot: A transmute cast twice in a row with the button ready (docs/mod-tofu-no-crafting-cd.png) -->

- Zeroes the cooldown of 56 craft spells and the Salt Shaker.
- Clears the client's cooldown display after each craft, so the button does not stay grey until relog. No client patch needed.

## Install

Clone into `modules/` of your AzerothCore source, re-run CMake, and rebuild. Copy `conf/no_crafting_cd.conf.dist` to `no_crafting_cd.conf`.

MIT License. Spell list from [mod-profession-craft-cd](https://github.com/VenomekPL/mod-profession-craft-cd) by VenomekPL (MIT). Part of [Tofu Worldview](https://github.com/Tofu-Worldview-AzerothCore).
