# rhythmPatterns
Download `index.html` and open it in any web browser (desktop or mobile) to generate rhythmic patterns of eighth notes, quarter notes, and eighth-note triplets. No server, no other files, and no font installation needed.

The notation is drawn with the open source [MusiSync font](https://www.fontspace.com/musisync-font-f3723 ). A subset of it containing only the characters the app uses is embedded directly in `index.html`, so nothing needs to be installed.

Use the Option buttons to generate patterns of increasing complexity:

  1: eighth and quarter notes only
  
  2: everything in option 1, plus rests

  3: everything in option 2, plus eighth note triplets

  4: everything in option 3, plus rests in the triplets
  

Control the density of triplets for Options 3 and 4, by choosing a number between 0 and 1, inclusive. 0 is no triplets, 1 is all triplets.


__Sample Rhythm__

![Sample Rhythm](screenshot.jpg?raw=true )

__Regenerating the embedded font__

`Musisync-KVLZ.ttf` is the full source font. If the app starts using more MusiSync characters, add them to `--text` and replace the base64 data in the `@font-face` rule in `index.html` with the output (requires [fontTools](https://github.com/fonttools/fonttools): `pip install fonttools`):

```
pyftsubset Musisync-KVLZ.ttf --text="nqeEQT'ÓÕ" --no-hinting --output-file=subset.ttf
base64 -w0 subset.ttf
```
