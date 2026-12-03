# yigittamer1.github.io

Public pages for the apps (privacy policies, terms, support, link pages). Nothing here is secret: everything in this
repository is published as a web site.

## Layout

**Shared by every app (at the root, because Apple, Google or GitHub read them only there):**

| File | What it is for |
|---|---|
| `.well-known/apple-app-site-association` | Apple's universal-link file. One file for the whole site; every app has its own block inside (`appIDs` + its paths). Today: Sudoku (`/sudoku/p`), Cubico (`/cubico/open/*`). |
| `.nojekyll` | Empty. Tells GitHub Pages to publish the files as they are — without it, folders whose name starts with a dot (`.well-known`) are not published and no app's links work. |
| `app-ads.txt` | AdMob's check that the ads in the apps belong to this developer (all apps). |
| `index.html` | The site's home page with a card per app. |

**One folder per app — everything else of an app lives only there:**

| Folder | Contents |
|---|---|
| `sudoku/` | privacy, terms, support; `p/` = the shared-puzzle link page |
| `edgefall/` | privacy, terms, support |
| `metrik/` | the app's pages |
| `Xpensebudgetmanager/` | privacy policy |
| `cubico/` | `open/` (+ `daily/`, `stars/`, `level/`) = the page shown when a Cubico link is opened without the game installed; `icon.png`; privacy, terms and support will be added here |

To add an app: create its folder; if it needs links, add one block for it to `.well-known/apple-app-site-association`
(never change another app's block).
