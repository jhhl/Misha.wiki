# Skins
Skins are simply a dictionary of colors and styles to be picked up when rendering objects on screen.

The UI should allow drag + drop of a color onto the real or mock element, I think.

the list of elements:
- thematic color (main background)
- each degree button and corresponding dot in the scale UI
- capo buttons
- sliders
- pickers

The elements can point to the named skin element id in the skin
Each skin element probably has:
- id
- normal, highlighted, disabled(?)
- - background color
- - foreground color
- - edge color
- - text color
- - image(?)
- font, preferred size, lines, scaling, wrapping

Skins ship with a number of presets, but should be able to be customized both at the individual level and via relations when being defined (the formula will not be retained). 

Formulas may be:
- rainbow (for the scale buttons.. runs HSV over H from BG to FG color)
- angle off of a referent color
- contrast off of a referent color



