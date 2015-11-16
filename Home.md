**kancolle-auto** is a Kantai Collection expedition + combat automation tool. It was originally a fork of [these](https://github.com/amylase/kancolle-auto) [other](https://github.com/Yukariin/kancolle-auto) [projects/forks](https://github.com/kevin01523/kancolle-auto), but has since outgrown on them in scope and function. Some ideas were inspired by [another similiar tool](https://github.com/tantinevincent/Onegai-ooyodosan).

>**WARNINGS/DISCLAIMERS**

> Automation is against the rules, and I make no guarantees that you will not be caught and penalized using kancolle-auto! Be smart about it! Don't spam expeditions and sorties nonstop 24/7! Try to mimic a human as much as possible with your use of this tool!

> If you let kancolle-auto sortie you might lose ships! I haven't lost one in weeks and I'm fairly confident in the fleet damage status checking, but I make no guarantees! Also, if you let kancolle-auto use buckets, make sure you can spare them!

## Features
* **Expedition module** &mdash; automatic expeditions
  * Supports expeditions 1 ~ 32 and 35 ~ 40
  * Supports cold starts
    * If an expedition fleet has already come back on script start, kancolle-auto will resolve it
    * If an expedition was sent out prior to script start, kancolle-auto will determine how much time is remaining in the expedition
  * Ability to identify which expedition fleet has come back (please see the [Setup kancolle](mrmin123/kancolle-auto/wiki/Setup-kancolle) page)
* **Combat module** &mdash; automatic sorties and repairs
  * Supports automatic sortie to all maps up to 6-1, including Extra Operations
    * **Note:** kancolle-auto cannot automatically choose a node on forking nodes, but can continue as normal if the user intervenes by choosing one
  * Allows for user to specify the number of combat nodes, formation for each node, and whether or not to engage in night battle for each node
  * Allows for user to specify damage thresholds for both retreat and repair &mdash; kancolle-auto will automatically retreat if a ship is at or below damage threshold, and automatically repair ships if they are at or below the damage threshold
  * Allows for user-specified repair length limit &mdash; kancolle-auto will use a bucket to repair the ship if its repair time is above this limit
  * Allows for user to specify whether or not fatigue/morale should be checked before sortieing &mdash; kancolle-auto can wait for ship fatigue/morale to recover before sortieing
  * Allows for user to specify whether or not to sortie when port is full &mdash; kancolle-auto can wait for ship slots to open up before sortieing; useful for farming specific drops
* Ability to enable just the Expedition module, just the Combat module, or both
* **Quests module** &mdash; automatic quests
  * Rudimentary implementation with support for quests bd1, bd2, bd3, bd5, bw1, bw3, bw4, c2, c3, c4, c8, d2, d3, d4, d9, d11, e3, e4
  * Module resets and rechecks quests at 5AM JST (daily quest reset time)
* **Catbomb recovery** &mdash; if a catbomb is encountered and a compatible browser/viewer is being used, kancolle-auto can refresh kancolle to start its automated actions again
* **Random variations** to hopefully make the tool more difficult to detect
  * Random mouse click locations on all buttons
  * Uses random menu items to refresh Home screen
  * All wait/sleep timers are pseudo-random
* Separate `config.ini` file that contains all user variables for easier configuration and backup of configurations
* If using sikuli-script, the console will display feedback and timers to indicate when the next automated action will occur. The user can interact with kancolle during this time to set quests, do development/construction/modernization, re-organize fleets, and more

## Compatibility
All browsers/viewers are compatible as long as the entirety of the Kancolle game window is visible at 100% scale.

The following browsers/viewers have catbomb-recovery support:
* All browsers with F5 as a valid refresh shortcut
* [KC3Kai](https://github.com/KC3Kai/KC3Kai) on Google Chrome/Chromium
* KanColleViewer
* [KanColleTool](https://github.com/KanColleTool/KanColleTool/) v0.9.5+ (via 'Get API Link' menu option)
* [Electronic Observer](https://github.com/andanteyk/ElectronicObserver) ([English ver.](https://github.com/RyuuKitsune/ElectronicObserver))
