# Christmas Village

A walkable 3D Christmas card that runs in the browser, on phones and computers. Send a friend the link with their name on the end, and the village greets them.

**[Open the village](https://rushikeshawad.github.io/christmas-village/)**

![A snowy village at night with a lit Christmas tree, a carousel and a welcome sign](village.jpg)

## Send it to a friend

Add `#` and their name to the link. Use a hyphen for a space.

```
https://rushikeshawad.github.io/christmas-village/#Holly
https://rushikeshawad.github.io/christmas-village/#Holly-and-Nick
```

The name appears in the greeting and on the sign over the village gate. The part after `#` stays in the browser and is never sent to a server.

## What's inside

- 45 snow-covered houses, a decorated tree, market stalls, a carousel and villagers
- Four views: look around, walk, ride the train, fly with Santa
- Night, morning and dusk
- Fireworks and three traditional carols

## How it works

- **No 3D models.** Every house, tree and reindeer is made of simple shapes placed by code with [Three.js](https://threejs.org).
- **Made for phones.** Repeated shapes are drawn together with instancing, the village shadows are drawn once, and picture sharpness drops automatically on slower devices.
- **No audio files.** The carols are played live by a small music box synthesiser using the Web Audio API.
- **A fallback.** If a browser can't show 3D, it shows a picture of the village with the greeting.
- **No build step.** One HTML file plus the Three.js library.

## Run it locally

```
git clone https://github.com/RushikeshAwad/christmas-village.git
cd christmas-village
python3 -m http.server
```

Then open http://localhost:8000.

## Credits

Idea and direction by [Rushikesh Awad](https://github.com/RushikeshAwad). Code written with Claude, by Anthropic.

Three.js is used under the MIT licence, see `three.LICENSE.txt`. Fonts: Berkshire Swash and Nunito, from Google Fonts.
