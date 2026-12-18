# Memory Palace: Countries

Learn all 195 countries and their capitals with a memory palace: 17 rooms, one per region.
Walk, Recall and Drill modes. Works offline and can be added to a phone's Home Screen.

## Files

- `index.html` - the app, including every country and capital
- `sw.js` - offline support. **Bump `VERSION` in this file whenever any file changes**, or phones keep the old copy.
- `manifest.webmanifest`, `icons/` - Home Screen name and icon (`icons/source/icon.html` is the drawing)
- `fonts/` - Unbounded and Inter (SIL Open Font License), bundled so the app looks right offline

## Your palace

Your spots, images, levels and scores are stored on each device (`localStorage`, key `mp195`).
Use **Floor plan -> Backup -> Export / Import**. Import merges entry by entry (newest wins) and never deletes.
Never commit exported palace files to this repo: they describe real places in your life.

Originally built as a Claude artifact.
