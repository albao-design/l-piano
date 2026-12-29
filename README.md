# L Piano

A falling-notes play-along for learning songs on a keyboard, made for tablets.
Notes drop onto an on-screen piano; tap the key as each bar lands, or turn on the
microphone and play a real keyboard.

**Play it:** https://albao-design.github.io/l-piano/

## Adding a song

**On your own device (no code):** tap the song title, then "Add a MIDI file" and pick a
`.mid` file. The song is saved on that device only.

**For everyone (built in):** songs live in the `BUILTIN` list near the top of the script
in `index.html`. Each song looks like this, with times counted in half-beats
(8 per bar in 4/4) and keys as MIDI numbers (60 is middle C):

```js
{id:'my-song', title:'My Song', sub:'Right hand', bpm:120, lo:48, hi:67,
 mine:[[0,60,2],[2,62,2]],            // her notes: [start, key, length]
 band:[[0,48,8]],                     // backing the tablet plays: [start, key, length]
 parts:[{name:'Verse',from:0,to:32}]} // practice parts: from/to in half-beats
```

`lo` and `hi` set the lowest and highest key shown. Commit to `main` and the site
updates in about a minute.

## Notes

- Everything is in one file, `index.html`. There is nothing to build or install.
- The microphone needs the page opened in a browser over https, which GitHub Pages provides.
