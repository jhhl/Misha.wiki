# MISHA

Misha is based on the idea of using dynamic relative intervals instead of absolute notes to play music. 
Usually, those intervals navigate through a scale and play notes via MIDI, but this basic idea can be expanded:

 - the controls navigate through a more arbitrary graph of choices
 - choices choose chords
 - polyphonic choices build chords
 - polyphonic choices  build chords and schedule notes to be played in an arpeggiated sequence
 - meta information (position and movement within a button's active region) gets mapped to continuous controls and pitch
 - the app should participate in the iOS Musical ecosystem: AUv3, Ableton Link, AudioShare, iOS Files and iCloud sharing

Many of these features may not be included in the product in the MVP phase. I'd like the internals, though, to reflect those ideas for expansion later. 

## User Interface
 - Universal app, AUv3 style adaptive, resizable views
 - has Skins, associated with saved patches
 - leave lots of room for active areas
 - I'd like to be able to choose between the Eurorack scale display and my more generalized tone spiral

## MIDI
 - needs to discover sources and destinations for MIDI streams
 - channels, velocity mapping, MIDI zoning may be needed
 - MIDI learning can map external controller buttons and other capabilities to external controllers or apps

## [[Scales]]
 - a nice bunch of western scales
 - accommodate harmonic minor, and expand that idea
 - microtonal scales, reading Scala files or generating them

## Presets
 - [[Presets]] should save a lot of parameters directly.

 