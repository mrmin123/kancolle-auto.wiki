You should set up Kancolle in the following ways for kancolle-auto to work properly:

* Set up your fleets properly, as kancolle-auto does NOT set up your fleets for you. It is up to the you to ensure that the fleets being deployed are able to complete their expeditions and sorties.
* ~~Make sure your fleets have the default names (第1艦隊, 第2艦隊, 第3艦隊, 第4艦隊). This is to make the script be able to identify which expedition fleet has come back.~~
  * ~~**OR:** If you want to retain your custom fleet names, please update `returned_fleet2.png`, `returned_fleet3.png`, and `returned_fleet4.png` as you see fit from the post-expedition screen.~~
  * The above is now deprecated as of [r3](https://github.com/mrmin123/kancolle-auto/releases/tag/r3): kancolle-auto is now no longer dependent on fleet names.
* If the combat module is enabled, make sure there are no ships in your port not assigned to fleet 1 that are at or below the repair threshold you have specified. Otherwise, the script may repair/use buckets on them as well.
* If you have multiple monitors, make sure your Kancolle window is on the main monitor. Otherwise, Sikuli will have issues finding the correct window.