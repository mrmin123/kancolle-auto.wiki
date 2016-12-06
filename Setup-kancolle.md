You should set up Kantai Collection in the following ways for kancolle-auto to work properly:

* If you have multiple monitors, make sure your Kantai Collection window is on the main monitor. Otherwise, Sikuli will have issues finding the correct window.
* Make sure your Kantai Collection window is scaled to its original/100% size. kancolle-auto will otherwise crash on startup.
* Set up your fleets properly, as kancolle-auto does NOT set up your fleets for you. It is up to the you to ensure that the fleets being deployed are able to complete their expeditions and sorties.
* If the combat module is enabled, make sure there are no ships in your port not assigned to fleet 1 that are at or below the repair threshold you have specified. Otherwise, the script may repair/use buckets on them as well.