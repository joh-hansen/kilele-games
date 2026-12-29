# Kilele Games

A growing collection of independent browser games across many categories (action, puzzle, strategy, sports, quiz, educational, kids, simulation and tools). *Kilele* is Swahili for "summit".

**Play:** https://kilele-games.vercel.app  *(replace with your live link)*

## Games
| Game | Category | Folder |
|---|---|---|
| KILELE: Summit Assault (soldier shooter) | Action | `games/kilele-summit-assault/` |
| Konda: Daladala Conductor (3D time management) | Management | `games/konda/` |
| Kilele Climb (3D Kilimanjaro expedition) | Adventure | `games/kilele-climb/` |
| Great Migration (3D wildebeest herd, Three.js) | Survival | `games/great-migration/` |
| Boda Boda Rush 3D (motorbike taxi, Three.js) | Action | `games/boda-boda-rush-3d/` |
| Boda Boda Rush Classic (2D version) | Action | `games/boda-boda-rush/` |

## Structure
```
index.html      portal (reads games.js)
games.js        list of games shown on the portal
games/<slug>/   one self-contained folder per game (any file structure or tooling)
_template/      starter to copy for a new game
shared/         optional shared code (games are independent by default)
vercel.json     hosting config
```

## Add a game
1. Copy `_template/` to `games/<slug>/` and build your game there.
2. Add a 16:9 `thumb.svg` (or png).
3. Add an entry in `games.js` with a `category` (Action, Puzzle, Strategy, Quiz...) and `tags`.
4. Commit and push. Vercel redeploys automatically.

Rules: relative asset paths only, prefix localStorage keys with the slug, no imports from other games.
Games built with a bundler: set a relative base (Vite `base: './'`) and commit the build output, or deploy that game as its own Vercel project.

## Run locally
Open `index.html` in a browser (games.js loads without a server). Or run `npx serve .`.

## License
MIT, see `LICENSE`.
