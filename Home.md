**kancolle-auto** is an expedition + combat automation tool. It was originally a fork of [these](https://github.com/amylase/kancolle-auto) [other](https://github.com/Yukariin/kancolle-auto) [projects/forks](https://github.com/kevin01523/kancolle-auto), but has since outgrown on them in scope and function. Some ideas were inspired by [another similiar tool](https://github.com/tantinevincent/Onegai-ooyodosan).

## Features
* Expedition module (automatic expeditions)
    * Determines how much time is remaining for expeditions sent out before script start
    * Identifies which expedition fleet has come back (see Setup Requirements)
    * Handles already-returned or immediately returning expeditions on cold start
* Combat module (automatic sorties and repairs)
    * Allows for user to specify the map, number of nodes, formation for each node, and whether or not to engage in night battle for each node
    * Allows for user-specified damage threshold - will not sortie and instead repair any ship at or below this threshold
    * Allows for user-specified repair length threshold - will use bucket if repair timer is above this threshold
    * Automatic node decisions are NOT supported (although it's entirely possible for the user to choose the desired node even while the script is running)
    * Module can be turned off
* Separate `config.ini` that contains all user variables for easier configuration
* Random variations added to certain actions to hopefully make the tool more difficult to detect
    * Uses random menu items to refresh Home screen
    * Wait/sleep timers are pseudo-random
* Console timer indicates when next automated-action will occur - the user can interact with Kancolle during this time (set Quests, do Development/Construction, re-organize fleet, etc)
    * When script starts up again, it can navigate back to the Home screen and continue its automated actions as long as the game is not mid-Sortie
* Improved error catching and handling

## Compatibility
All browsers/viewers are compatible as long as all of the Kancolle game window is visible at 100% scale.

The following browsers/viewers have catbomb-recovery support:
* All browsers with F5 as a valid refresh shortcut
* [KC3Kai](https://github.com/KC3Kai/KC3Kai) on Google Chrome/Chromium
* KanColleViewer
* [KanColleTool](https://github.com/KanColleTool/KanColleTool/)
* [Electronic Observer](https://github.com/andanteyk/ElectronicObserver) ([English ver.](https://github.com/RyuuKitsune/ElectronicObserver))
