# Solitaire: file structure

Every tracked file in the private source repository, 130 in all, as of the current main branch. Directories deeper than three levels, and long lists of files, are summarized.

```
├── .github/
│   └── workflows/
│       └── ci.yml
├── e2e/
│   ├── game.spec.ts
│   ├── helpers.ts
│   ├── phone.spec.ts
│   └── visual.spec.ts
├── public/
│   ├── _headers
│   ├── apple-touch-icon-180x180.png
│   ├── favicon.ico
│   ├── icon.svg
│   ├── maskable-icon-512x512.png
│   ├── pwa-192x192.png
│   ├── pwa-512x512.png
│   └── pwa-64x64.png
├── scripts/
│   ├── bench-solver.ts
│   ├── build-deals.ts
│   ├── deal-worker.ts
│   └── icons.ts
├── src/
│   ├── deals/
│   │   ├── bank-draw1.json
│   │   ├── bank-draw3.json
│   │   └── bank.ts
│   ├── engine/
│   │   ├── analysis.ts
│   │   ├── apply.ts
│   │   ├── cards.ts
│   │   ├── deal.ts
│   │   ├── movegen.ts
│   │   ├── rng.ts
│   │   ├── rules.ts
│   │   ├── stock.ts
│   │   └── types.ts
│   ├── game/
│   │   ├── heldBack.ts
│   │   ├── persist.ts
│   │   ├── session.ts
│   │   └── timer.ts
│   ├── solver/
│   │   ├── autoFinish.ts
│   │   ├── client.ts
│   │   ├── rewind.ts
│   │   ├── solve.ts
│   │   └── worker.ts
│   ├── store/
│   │   ├── recent.ts
│   │   ├── settings.ts
│   │   ├── stats.ts
│   │   └── storage.ts
│   ├── styles/
│   │   ├── chrome.css
│   │   ├── global.css
│   │   ├── table.css
│   │   └── themes.css
│   ├── ui/
│   │   ├── cards/
│   │   │   ├── paint.ts
│   │   │   └── suits.ts
│   │   ├── dialogs/
│   │   │   ├── AppearancePreview.tsx
│   │   │   ├── GameSheet.tsx
│   │   │   ├── ImportForm.tsx
│   │   │   ├── Modal.tsx
│   │   │   ├── MoreSheet.tsx
│   │   │   ├── NoMovesDialog.tsx
│   │   │   ├── ResultDialog.tsx
│   │   │   ├── SettingsDialog.tsx
│   │   │   ├── StatsDialog.tsx
│   │   │   ├── TilePicker.tsx
│   │   │   └── sheetDrag.ts
│   │   ├── Card.tsx
│   │   ├── CardFront.tsx
│   │   ├── Icon.tsx
│   │   ├── InstallBanner.tsx
│   │   ├── Readout.tsx
│   │   ├── Table.tsx
│   │   ├── TableSwitch.tsx
│   │   ├── ThumbBar.tsx
│   │   ├── Toast.tsx
│   │   ├── Toolbar.tsx
│   │   ├── WinCascade.tsx
│   │   ├── announce.ts
│   │   └── … and 16 more files
│   ├── App.tsx
│   └── main.tsx
├── tests/
│   ├── deals/
│   │   └── bank.test.ts
│   ├── engine/
│   │   ├── analysis.test.ts
│   │   ├── apply.test.ts
│   │   ├── deal.test.ts
│   │   ├── movegen.test.ts
│   │   └── stock.test.ts
│   ├── game/
│   │   ├── heldBack.test.ts
│   │   ├── persist.test.ts
│   │   ├── session.test.ts
│   │   └── timer.test.ts
│   ├── solver/
│   │   ├── autoFinish.test.ts
│   │   ├── rewind.test.ts
│   │   └── solve.test.ts
│   ├── store/
│   │   └── store.test.ts
│   ├── ui/
│   │   ├── announce.test.ts
│   │   ├── appClass.test.ts
│   │   ├── boost.test.ts
│   │   ├── cardFront.test.ts
│   │   ├── focus.test.ts
│   │   ├── format.test.ts
│   │   ├── haptics.test.ts
│   │   ├── installHint.test.ts
│   │   ├── layout.test.ts
│   │   ├── paint.test.ts
│   │   ├── sheetDrag.test.ts
│   │   ├── turnEffect.test.ts
│   │   └── useSolver.test.ts
│   ├── fixtures.ts
│   ├── helpers.ts
│   ├── localStorage.ts
│   └── smoke.test.ts
├── .gitignore
├── README.md
├── index.html
├── package-lock.json
├── package.json
├── playwright.config.ts
├── pwa-assets.config.ts
├── tsconfig.json
├── vite.config.ts
└── wrangler.jsonc
```
