# Chord Mode

The idea of chord mode is to get some polyphony in to this app. These chords could be specified as degrees from  the cursor, so:
```
                          chord: -7 -3 0 2 4 

 ....  A1 <-> Bb1<-> C2 <-> D2 <-> E2 <-> F2 <-> G2 <-> A2 <-> Bb2<->  C3 ....
       -5     -4     -3     -2     -1     0       1      2      3       4
                     C2                   F2            A2             C3
 G1                         D2                   G2            Bb2             D3
       A1                          E2                   A2             C3            E3
... etc

```
There are a few ways chord mode could be implemented.

 - you simply pick more notes from the scale at fixed distances from the cursor note. This being a linear, repeating scale, you could also add bass notes and upper 7ths and 9ths.
 - seeing as this is a directed graph, we pick the notes from fixed offsets of the degree rays of the graph (might require a great number of rays, although that's not a problem for the computer)
 - for dense microtonal scales, you might specify intervals (as scale schemes) and pick the current scale's ( graph's) closest approximation to those intervals.
 - the Capo scaling should interact as usual.
