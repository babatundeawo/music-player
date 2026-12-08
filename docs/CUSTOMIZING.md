# Customizing

**Add your own songs**
1. Copy your `.mp3` files into the `music` folder.
2. Open `tracks.json` in Notepad and add one block per song, with a comma between blocks:
```json
{ "title": "My Song", "artist": "My Name", "src": "music/my-song.mp3", "hue": 200 }
```
`hue` is a number from 0 to 360 that sets the colour of the player when that song is playing. Only use music you own or have permission to use.

**Remove the demo songs:** delete their blocks from `tracks.json` and their files from `music`.

**Change colours:** open `index.html` and edit the values at the top of the `<style>` block (`--bg`, `--fg`, and the dark and light sets).

**Replace the app icons:** replace the four PNG files in `icons` and `favicon.svg`, keeping the same names and sizes (192, 512, maskable 512, apple-touch 180).

**After a change that affects the app files:** change `pulse-v1` to `pulse-v2` at the top of `sw.js` so phones pick up the update.
