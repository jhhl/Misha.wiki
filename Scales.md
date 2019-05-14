# Scales

A scale is really the way the degree buttons map to intervals. A scale is like a directed graph. 

```
 ....  A1 <-> Bb1<-> C2 <-> D2 <-> E2 <-> F2 <-> G2 <-> A2 <-> Bb2<->  C3 ....
              -4     -3     -2     -1     0       1      2      3       4

```
This simple graph is generated on the fly from a scale interval scheme and a base note. If the scale repeats, it can extend over the whole range of MIDI.

Scale interval schemes are simple patterns that describe the intervals between degrees of the scale. 
2,2,1,2,2,2,1 is a familiar diatonic scale, as expressed in 12ED2 tones. 

Another scheme could use cents values instead:
`200,200,100,200,200,200,100`
or for a Just scale, using just notation
`9/8,10/9,16/15,9/8,10/9,16/15`
or for an equal temperament:
`1\19` or `1:19` (which is easier to type on an iPhone)
or for an equal division of a non-octave:
`1:4@5/4`

Internally, Misha is using MIDI note numbers to represent pitches, although the target synthesizer may have its MIDI notes mapped to any octave - in fact there's no way to know the actual frequency (if any) of those notes. 
To be more flexible, Misha's notes are in double precision `dmidi` numeric format. 

Because Misha's buttons are kind of limited to n (usually 4) scale degrees up or down, the original design also added in a capo like feature that runs on its own scale system, for example, 1 12ED2 semitone up or down. 
That really means there are two scales crossing each other, in case multiple taps on the capo move the scale up some more, and they look like this now, if the capo scale is 1:12.

```
+2)  .  B1 <-> C#2<-> D#2<-> E2 <-> F#2<-> G#2<->A#2 <-> B2 <-> C3 ....
+1)  .  A#1<-> C2 <-> C#2<-> D#2<-> F2 <-> F#2<-> G#2<-> A#2<-> B2 <->  C#3 ....
 0)  .  A1 <-> Bb1<-> C2 <-> D2 <-> E2 <-> F2 <-> G2 <-> A2 <-> Bb2<->  C3 ....
-1)  .  A1 <-> Bb1<-> B1 <-> Db2<-> Eb2<-> E2 <-> Gb2<-> Ab2<-> A2 <->  B2 ....
-2)  .  Ab1<-> A1 <-> Bb1<-> C2 <-> D2 <-> Eb2<-> F2 <-> G2 <-> Ab2<->  Bb3 ....
               -4     -3     -2     -1     0       1      2      3       4
```

That works pretty well for many well - understood scales and tuning systems. 
It can also accommodate concepts like melodic minor, which would need some adaptations to the scale scheme.  In this case, the down button may not go back to the note that was used to get there via an up button. In this case, the two different intervals collapse to the same note eventually.

```
  (we need a notation that separates the up and down intervals, I'm using |.)
            2,     1,     2,     2,     1,    3|2,   1|2,   2,     1
   ...  A1 <-> B1 <-> C2 <-> D2 <-> E2 <-> F2 --> Gb2--> A2 <-> B2 <->  C3 ...
   ...  A1 <-> B1 <-> C2 <-> D2 <-> E2 <-> F2 <-- G2 <-- A2 <-> B2 <->  C3 ...

        0       1      2      3       4     5     6      7      8       9
```
This simple trick can make for a huge number of variant scales and hidden melodies. It can cause trouble if the ups and downs don't collapse and end up repeating for the interval same though. 

This is still pretty understandable. But most generally, the scale could be considered a directed graph with 9 (in this case) directed rays to the next node.  And since the nodes can have any value, the same note can be several places in the graph with different rays mapped to the degree buttons. 
```
                                 cursor 
        | -4  | -3  | -2  | -1  | 0   |  1  |  2  |  3  |  4  |
      --+-----+-----+-----+-----+-----+-----+-----+-----+-----+
   0 C2 |5 F1 |7  G1|9 A1 |11 B1| 0 C2| 2 D2| 4 E2| 5 F2| 7 G2|    
   1 C#2|6 F#1|8 G#1|10A#1|0  C2|1 C#2| 3 D#2|5 F2|6 F#2|8 G#2|    
    
```

In this case, it starts acting like the program [NODAL](http://nodalmusic.com/index.html). Nodal is awesome and I think abandonware. 

## Scale display

In the Eurorack version, the scale is displayed in a big pie with octave markers below it indicating the octave. This is not appropriate if there's a [[Chord Mode]] in effect, because the notes of the chords should be displayed in whichever octave makes sense. I'd suggest using my Tone Spiral to represent the scale, the change being the view is of a range of frequencies and not intervals. The positions of the cursor is noted in the scale,  and in chord mode, the notes in the chord.

The Scale display might be a great way to soundlessly reset the cursor as opposed to the home key.
Multi touch could be a good way to set up the chords too, if not using a preset. 