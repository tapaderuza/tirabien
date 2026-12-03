# TiraBien ♻️ — which bin does it go in?

Point your phone at any item (or type its name) and TiraBien tells you **which bin it goes in in Málaga**, why people usually get it wrong, and **where the nearest real container is**, with walking time and a map. In Spanish and English.

- **AI runs on your device.** A SigLIP vision model (ONNX, ~100 MB, cached after the first use) runs in a web worker. Photos are never uploaded; there is no account and no backend.
- **The AI never decides the bin.** It only recognises *which catalog item* the photo looks like. The bin comes from 73 hand-written rules based on public Limasam, Ecoembes and Ecovidrio guidance (not audited by Limasam; see Limits). When the model is unsure it says so and asks you to pick.
- **Real data.** 14,400 container locations: Ayuntamiento de Málaga open data (glass, clothes, oil, batteries; CC BY 4.0) and OpenStreetMap (yellow, blue, grey, brown bins, clean points, pharmacies; ODbL). Nearest-container search uses a grid index verified against brute force.
- **Works with no signal.** Installable as an app (web manifest) with a service worker: after the first visit, search, photo recognition and the nearest-container list work offline; only the map tiles need a connection, and the app says so.
- **"Wrong answer?"** on every result: you say what it really was, the report is kept on your phone only, and you can copy your reports as text to send them if you want. Nothing is sent automatically.

**Live demo: https://tapaderuza.github.io/tirabien/**

![Search "brik": yellow bin, the common mistake, and the three nearest real yellow containers on the map](docs/screenshot-brik.jpg)

## Why

Picture someone in a Málaga kitchen with a drink carton in one hand and a greasy pizza box in the other, standing in front of four bins and guessing. Most people want to recycle properly; they just do not know the rules, and the rules are not obvious. One wrong item can spoil a whole bag of good recycling, so a guess made with good intentions still ends up as rubbish. TiraBien is for that moment: point the phone, get the right bin and the reason, and see the nearest real container on the way out.

In Spain roughly three in ten items in the yellow bin are not packaging at all (Ecoembes' own characterisation figures, 28.6 % in 2020). The mistakes are systematic and predictable: drink cartons put in the blue bin, thermal receipts and dirty napkins treated as paper, drinking glasses in the glass igloo, toys and toothbrushes in the yellow bin because they are plastic. TiraBien answers exactly those cases, with the reason.

## How the model decides

- **Zero-shot SigLIP** (`Xenova/siglip-base-patch16-224`, int8 ONNX) in a Web Worker. There is no labelled dataset of Malaga's bins, so nothing is trained: 77 text labels (70 catalog items, each the average of two or three plain-English phrasings, plus 7 "not waste" labels such as a person, an animal or a screen) are embedded offline by `scripts/build-embeddings.mjs`. Only the vision tower ships.
- **The bin, not the item.** `decide()` in [`src/classify.ts`](src/classify.ts) adds up the probability of every item that goes in the same bin. Exact item top-1 is 65.8 %, but the right bin comes out 79.4 % of the time.
- **Three levels plus a refusal.** Confident (bin probability ≥ 0.9 and item ≥ 0.45), likely (asks you to confirm), unsure (shows its top three and asks you to pick), and "not waste" when those labels hold more than half the probability.
- **The AI never picks the bin.** It only says which catalog item the photo looks like; the bin, the reason and the usual mistake come from the hand-written catalog with its sources.

## How good is the vision?

Measured on 272 real Wikimedia Commons photos of 37 items (search results, not hand-picked; 22 photos that plainly did not show the item were removed and are listed with reasons in [`eval/excluded.json`](eval/excluded.json)). Full report: [`eval/RESULTS.md`](eval/RESULTS.md).

| | |
| --- | --- |
| Correct bin when the app answers *confidently* | **96.8 %** (150/155, 57 % of photos) |
| Correct bin if forced to answer every photo | 79.4 % |
| Exact item in the top 3 | 84.6 % |
| Speed in the browser (WASM, CPU) | about 2 s per photo |

The confidence threshold was picked from the sweep in that report using the same photos, so read 96.8 % as optimistic. Below the threshold the app shows its top candidates and asks instead of guessing. **Phone photos.** On 40 photos the author took at home with a phone (18 items, none removed) the bin is right 91.7 % when confident (11/12) and 70.0 % if forced to answer every photo; see [`eval/RESULTS-phone.md`](eval/RESULTS-phone.md), which also records a catalog change that was tried and rejected because it hurt the held-out set. Not evaluated: items outside the 73 in the catalog.

## Run it

```bash
npm install
npm test          # 88 unit tests
npm run dev       # http://localhost:5173
npm run build     # static site in dist/
```

Everything the app needs at runtime is already in `public/data/`. To rebuild the data:

```bash
npm run data:containers   # container locations (Málaga open data + OpenStreetMap)
npm run data:embeddings   # SigLIP text embeddings for the catalog (downloads ~330 MB once)
node scripts/fetch-eval-images.mjs && npm run eval   # re-measure accuracy
```

## Layout

| Path | What |
| --- | --- |
| `src/catalog.ts` | The rules: 73 items → bin, tip, common mistake, alternatives, visual prompts |
| `src/streams.ts`, `src/sources.ts` | The ten disposal routes and the official sources they cite |
| `src/search.ts` | Accent-insensitive Spanish/English search with typo tolerance |
| `src/classify.ts` | SigLIP scoring and the confident / likely / unsure / not-waste decision |
| `src/geo.ts`, `src/answer.ts` | Grid nearest-neighbour index, walking time, answer builder |
| `src/vision.worker.ts` | In-browser model (transformers.js, ONNX, WASM) |
| `scripts/` | Data and evaluation pipeline |

## Limits, stated plainly

- Objects outside the 73-item catalog are not recognised as "unknown": a camera lens photo, for example, came back as a confident "CD/DVD". The "not waste" labels only cover people, animals, scenes, screens, stages, nature and abstract images. Extending the catalog and adding an "unknown object" label is the next improvement.
- Málaga only. Rules and data are the city's; other municipalities differ.
- The rules are a careful reading of public guidance, not an official source. A few Málaga-specific details (for example which bulky items Limasam collects free) should be confirmed with Limasam before relying on them. Each answer links the sources it follows; corrections are welcome as issues.
- OpenStreetMap lists only 27 brown (organic) bins in the city, so the map for food waste is sparse; the app says when a stream has little or no data.
- Coffee capsules are flagged as *changing*: EU law has counted them as packaging since 12 Aug 2026, but Spain has not updated its rules yet.
- The first photo downloads ~100 MB of model weights; after that it works offline for the model (the map tiles still need a connection).

## AI assistance

The author chose the concept and the Malaga focus from options researched with an AI coding assistant (Claude Code), which was then used to design and write the code. The author reviews it and is responsible for what is published. Disposal rules were written from public guidance, not from Limasam's internal data.

## Licence

MIT. Data: see the credits above (CC BY 4.0 and ODbL).
