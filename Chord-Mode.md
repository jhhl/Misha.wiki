# Chord Mode

The idea of chord mode is to get some polyphony in to this app. These chords could be specified as degrees from  the cursor, so:
```
             1 3 5
   0 C2 |5 F1 |7  G1|9 A1 |11 B1| 0 C2| 2 D2| 4 E2| 5 F2| 7 G2|    

```
There are a few ways chord mode could be implemented.

 - you simply pick more notes from the scale at fixed distances from the cursor note. This being a linear, repeating scale, you could also add bass notes and upper 7ths and 9ths.
 - seeing as this is a directed graph, we pick the notes from fixed offsets of the degree rays of the graph (might require a great number of rays)
 - for dense microtonal scales, you might specify intervals (as scale schemes) and pick the current scale's ( graph's) closest approximation to those intervals.