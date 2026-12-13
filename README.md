# League of Legends A–Z Champion Tour

A single-page tracker for playing every League of Legends champion in alphabetical order, all 173 of them from Aatrox to Zyra.

The site's interface is in Turkish.

Live version (Claude artifact): https://claude.ai/artifact/ArQahzimEqVgMfV21M2PwV

## Features

- **Next-up card:** Shows the first champion in the alphabet you haven't played yet. You log the result with one click ("Kazandım" = won, "Kaybettim" = lost).
- **A–Z progress:** Each letter has a large glyph that fills in as you clear that letter. There is also a sticky letter rail and a progress bar marked at every letter boundary.
- **Stats:** Wins, losses, win rate, current streak and your last 6 champions.
- **Notes and edits:** Click any champion to change its result, add a note or clear the entry. The last action can be undone.
- **Search and filter:** Search by name or title (Turkish characters are ignored when matching) and filter by all, remaining or played.
- **Light and dark themes** and a mobile-friendly layout.
- **Backup and transfer:** Download or copy your progress as JSON, or load it from a backup. An import never deletes your existing entries; it only adds the ones you're missing.
- **Recovery from browser files:** If you've lost access to an older copy of the site, you can select your Chromium-based browser's `Local Storage/leveldb` folder (Chrome, Edge, Opera, Brave) to get your entries back. The folder is read only inside the page and never sent anywhere. Nothing other than this tracker's entries is read.

## Running it

There's nothing to install. Open `index.html` with the `assets` folder next to it. You can also serve it locally:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

It also works on GitHub Pages as is.

## Where progress is stored

- **When opened as a Claude artifact:** The owner and any visitors allowed to save keep their progress in their own Claude account (`data/users/<user>`). It's the same on every device.
- **Everywhere else:** Progress lives in the browser's `localStorage` under the key `azTur.local.v1`. Clearing your browser data erases it, so take a backup now and then.

Entry format:

```json
{ "Aatrox": { "r": "W", "at": 1764000000000, "note": "8/3/12, mid lane" } }
```

`r` is the result (`W` win, `L` loss), `at` is when the entry was first logged (ms), and `note` is the note.

## Data sources

The champion list, titles and portraits come from Riot Games' Data Dragon (patch 16.23.1).

## Legal

This project isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing League of Legends. League of Legends and all associated names and images are trademarks or property of Riot Games, Inc.
