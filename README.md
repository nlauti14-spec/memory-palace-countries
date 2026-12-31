# Memory Palace

A memory palace with a wing for every subject: countries and capitals (18 rooms), a Bible timeline (11 rooms of a house), and wings you build yourself.
Walk, Recall and Drill modes, a daily spaced-review walk, a world map of hit rates, and Places (real routes that fill a room's spots). Works offline and can be added to a phone's Home Screen.

## Files

- `index.html` - the app, including the built-in countries and Bible wings
- `map.json` - country shapes for the world map
- `sw.js` - offline support. **Bump `VERSION` in this file whenever any file changes**, or phones keep the old copy.
- `manifest.webmanifest`, `icons/` - Home Screen name and icon (`icons/source/icon.svg` is the drawing)
- `fonts/` - Unbounded and Inter (SIL Open Font License), bundled so the app looks right offline

## Your palace

Your spots, images, levels and scores are stored on each device (`localStorage`, key `mpx`; suggested images in `mpx-sug`).
Use **Floor plan -> Backup -> Export / Import**. Import merges entry by entry (newest wins) and never deletes.
Never commit exported palace files to this repo: they describe real places in your life.

Matches the Claude artifact, except that cloud save and "Make a scene" only work inside Claude.
The two copies don't sync: move progress between them with a backup.

## Feature ideas

**Suggest a feature** in the app saves ideas on the device and submits them as GitHub issues on this repo
(filled in, then confirmed on GitHub). The code is `ideas.js`, the same file in every app.
