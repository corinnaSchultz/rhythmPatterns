# rhythmPatterns
Download `index.html` and open it in any web browser (desktop or mobile) to generate rhythmic patterns of eighth notes, quarter notes, and eighth-note triplets. No server, no other files, and no font installation needed.

The notation is drawn with the open source [MusiSync font](https://www.fontspace.com/musisync-font-f3723 ). A subset of it containing only the characters the app uses is embedded directly in `index.html`, so nothing needs to be installed.

Use the Option buttons to generate patterns of increasing complexity:

  1: eighth and quarter notes only
  
  2: everything in option 1, plus rests

  3: everything in option 2, plus eighth note triplets

  4: everything in option 3, plus rests in the triplets
  

Control the density of triplets for Options 3 and 4, by choosing a number between 0 and 1, inclusive. 0 is no triplets, 1 is all triplets.


__Playing the rhythm__

Below the notation, press __Play__ to hear the rhythm as clicks. Playback starts with a one-measure count-in. Options:

  - __Tempo__: beats per minute (30 to 240). Changes take effect the next time the rhythm loops.

  - __Metronome tick__: plays a lower tick on every beat underneath the rhythm clicks.

  - __Swing__: plays eighth notes swung (long-short, like a triplet) instead of straight. Off-beat eighths, including those after an eighth rest, move to the last third of the beat. Written triplets are unchanged.

  - __Loop__: repeats the rhythm until you press __Stop__. The final bar line flashes each time it loops back.

Generating a new rhythm stops playback.

__Sample Rhythm__

![Sample Rhythm](screenshot.jpg?raw=true )

__Regenerating the embedded font__

`Musisync-KVLZ.ttf` is the full source font. If the app starts using more MusiSync characters, add them to `--text` and replace the base64 data in the `@font-face` rule in `index.html` with the output (requires [fontTools](https://github.com/fonttools/fonttools): `pip install fonttools`):

```
pyftsubset Musisync-KVLZ.ttf --text="nqeEQT'ÓÕ" --no-hinting --output-file=subset.ttf
base64 -w0 subset.ttf
```
