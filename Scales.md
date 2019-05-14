# Scales

A scale is really the way the degree buttons map to intervals. A scale is like a directed graph. 

```
 ....  A1 <-> B1 <-> C2 <-> D2 <-> E2 <-> F2 <-> G2 <-> A2 <-> B2 <->  C3 ....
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
+2)  .  B1 <-> C#2<-> D#2<-> E2 <-> F#2<-> G#2<->A#2 <-> B2 <-> C#3 ....
+1)  .  A#1<-> C2 <-> C#2<-> D#2<-> F2 <-> F#2<-> G#2<-> A#2<-> C3 <->  C#3 ....
 0)  .  A1 <-> B1 <-> C2 <-> D2 <-> E2 <-> F2 <-> G2 <-> A2 <-> B2 <->  C3 ....
-1)  .  Ab1<-> Bb1<-> B1 <-> Db2<-> Eb2<-> E2 <-> Gb2<-> Ab2<-> Bb2<->  B2 ....
-2)  .  G1 <-> A1 <-> Bb1<-> C2 <-> D2 <-> Eb2<-> F2 <-> G2 <-> A2 <->  Bb3 ....
               -4     -3     -2     -1     0       1      2      3       4
```


