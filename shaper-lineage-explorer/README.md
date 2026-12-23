# Shaper Lineage Explorer

An interactive version of the surfboard shaper lineage tree from *Surfing Magazine*: who learned from whom, from the 1910s to 2000. It has a desktop version and a phone version.

**Live site:** https://foomantics.github.io/shaper-lineage-explorer/
**Phone version:** https://foomantics.github.io/shaper-lineage-explorer/mobile/

> Subject to corrections. Names, dates and links may contain errors.

## Credits

- **Original tree:** George Orbelian and Kendall Nishimine (Essential Surfing), "Shapers: A Family Tree", *Surfing Magazine*, January 2007, sponsored by Surftech
- **Origins and shaper notes:** mainly Matt Warshaw's [*Encyclopedia of Surfing*](https://www.eos.surf)

This is an independent, non-commercial fan project. It isn't affiliated with or endorsed by any of the above. Any transcription errors are this project's.

## Files

```
index.html          desktop version (site home page)
mobile/index.html   phone version
```

Each version is a single HTML file with no build step or dependencies.

## Deploying to GitHub Pages

1. Push the files to the `main` branch of `foomantics/shaper-lineage-explorer`.
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, set the source to **Deploy from a branch**, then choose `main` and `/ (root)`. Save.
4. The site appears at the address above within a minute or two. Every push to `main` updates it.

To test locally first, run `python3 -m http.server` in the repo folder and open `http://localhost:8000/`.

## Features

- Pan and zoom the tree, which is laid out in decade lanes
- Tap or click a shaper to highlight their full lineage
- Search, jump to a decade, overview map and full screen
- A–Z list with decade and origin filters
- Origin colours, and *Encyclopedia of Surfing* notes for 59 shapers
- Shareable links to a single shaper, such as `…/shaper-lineage-explorer/#gerry-lopez`
- Light and dark mode

## Data

- 747 shapers and 603 mentor links (7 less certain), transcribed from the poster
- Checked against an independent scan of the poster (147 fixes) and against the *Encyclopedia of Surfing* (18 origins, 11 spellings)
- Origins aren't on the poster. 187 are known; the rest are marked Unknown.
- Encyclopedia notes are this project's own summaries. Full entries need a subscription.

Built with AI assistance (Claude). A person reviewed every change.

## Known limitations

- Each shaper has only one mentor, as drawn on the poster
- The tree ends at 2000, and important shapers are missing, as the original creators acknowledged
- A few spellings are unconfirmed

## Corrections

Open an issue with the fix. Each one is a single-line change to the data.

## License

The code is © the repository owner. The tree's content belongs to its original creators and isn't covered by any license in this repository.
