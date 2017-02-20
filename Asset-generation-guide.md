## General Guidelines
All image assets should be generated and saved as PNG-24 lossless.

In general, when kancolle-auto finds a match on-screen, it is designed to click in a random (x,y) coordinate within the match itself. This means that if you generate an image for kancolle-auto to match and click on, the entirety of that image must be clickable in-game. Any portion of the generated image that does not act as a clickable location in-game will lead to sporadic failures downstream.

Examples:

| Good | Bad (w/ caveat) |
| :---: | :---: |
| ![menu_main_sortie.png](https://github.com/mrmin123/kancolle-auto/blob/master/kancolle_auto.sikuli/menu_main_sortie.png) | ![https://github.com/mrmin123/kancolle-auto/blob/master/kancolle_auto.sikuli/combat.sikuli/2017-01-winter/_node_E-2-E.png](https://github.com/mrmin123/kancolle-auto/blob/master/kancolle_auto.sikuli/combat.sikuli/2017-01-winter/_node_E-2-E.png) |
| Every part of this image is a button in-game | Only the center circle of this image is a valid button in-game! As-is, this is unusable! |

The caveat for the above bad example is that we would specify a smaller valid clickzone for this image within kancolle-auto (see below).

## Sortie panel assets
The 'sortie panel' is the big image/panel you press to select which world or event you'd like sortie to. When generating these images the primary thing to keep in mind is how the sortie panel could change as the player progresses through the level:

1. Is there a TP/HP bar? This would disappear once the level is cleared and its display is variable as the player progresses through the map, thus the area where the TP/HP bar is should be excluded for maximum compatibility.
2. Once the level is cleared, where would the S-rank medal go? The medals are variable and the S-rank medal is the largest, thus the area where the S-rank medal appears should be excluded for maximum compatibility.
3. When EOs are opened up, where does the EO arrows cover up the panel? Clicking on the EO arrows is different from clicking on the panel itself, thus any area where the EO arrows will appear should be excluded.
4. Does LBAS availability change over the course of the level? If LBAS availability changing is a known occurrence on the leevl, the LBAS banner location should be excluded.

Taking all of the above into consideration, this generally means that the horizontally the center 1/3 or 1/4, and vertically the bottom 1/2 of the panel images are the areas where these sortie panel assets will be derived from.

Examples:

| 2016 Spring | 2016 Fall | 2017 Winter |
| :---: | :---: | :---: |
| ![_event_panel_1-4.png](https://github.com/mrmin123/kancolle-auto/blob/master/kancolle_auto.sikuli/combat.sikuli/2016-02-spring/_event_panel_1-4.png) | ![_event_panel_2-1.png](https://github.com/mrmin123/kancolle-auto/blob/master/kancolle_auto.sikuli/combat.sikuli/2016-04-fall/_event_panel_2-1.png) | ![_event_panel_1-2.png](https://github.com/mrmin123/kancolle-auto/blob/master/kancolle_auto.sikuli/combat.sikuli/2017-01-winter/_event_panel_1-2.png) |
| 1-4 (E-4) | 2-1 (E-4) | 1-2 (E-2) |

## Node select and LBAS node assets

## Submarine switch assets