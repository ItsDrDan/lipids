# Lipid Lab (CHEM 3B Chapter 9: Lipids)

Study game for CHEM 3B lipids. Live at https://itsdrdan.github.io/lipids/

- `index.html` is the whole game (no build step). It loads the brand kit (`games/brand/itsdrdan.css`, `icons.js`, `embed.js`), `games/track.js` for anonymous stats, and the Final Boss lipid questions from `textbook/bank/lipids.json` for Final-exam review.
- Every molecule is drawn by the game's code (fatty acid line structures with real cis/trans geometry, triacylglycerols, waxes, phospholipids, sphingolipids, steroids, prostaglandins, leukotrienes, vitamin A, bilayers, transport diagrams).
- `ASSETS.md` lists the ChatGPT art (logo, 16 badges, 5 Lipo mascot moods) and where each file goes. Missing art falls back to brand-kit badges and a code-drawn mascot.
- Links: `?topic=<id>` opens one topic (e.g. `?topic=omega`, `?topic=lab` for the hands-on build-and-break bench); the old `?mode=fa|bb|lip|mem|clin|exam` links from the textbook still work. `?course=3B` is accepted and ignored.
- `meta.json` is the study hub card.
- Desktop layout (2026-12-15): Desktop layout (1100 px and wider: laptops and desktops). The topic picker runs down the left and the play card sits beside it, so a question shows on the first screen (the card starts at about 300 px instead of 800 to 1,060). Skill Check Prep, "practice missed" and ?topic= links now scroll through the shared ddView helper, so they also move the page inside Canvas. Phones and tablets are unchanged.
- (2026-12-30): 🎬 **Watch It Happen** button (shared `games/brand/watch.v1.js`): saponification. The animations live in the textbook repos; edit them there.
- (2026-12-30): **Watch It Happen** adds making an ester, cutting an ester, saponification, and adding H₂ to a C=C (hydrogenation).

Game design and chemistry by ItsDrDan. Code written with AI assistance (Claude) and checked by the author. © ItsDrDan, all rights reserved; free to play, reuse by permission only (see LICENSE).
