# PLA · Tràiler Valia 30 s

> Font de veritat: `PROMPT_TRAILER.md`. Pantalles, textos i dades: **app v.6 publicada** (`ufachord94.github.io/VALIA/`). Decisions a `docs/decisions.md`.

## Estat de les fases
| Fase | Estat |
|---|---|
| F0 · Pla i fotogrames clau | ✅ 26-11-2026 |
| **F1 · Animàtica** | ✅ 26-11-2026 · `out/esborrany_f1.mp4` (540 × 960, 900 fotogrames, 30,0 s) |
| F2 · Animació | Pendent |
| F3 · Poliment i so | Pendent: cal la pista de 120 BPM |
| F4 · Renderització, variants i verificació | Pendent |

## F1 · Criteris d'acceptació
| Criteri | Resultat | Prova |
|---|---|---|
| Trailer30 dura 900 fotogrames i cada bloc comença al fotograma del guió | ✅ | `npm test` (beats.test.ts) i ffprobe: 900 fotogrames, 30,000 s |
| Tots els talls en múltiples de 15; cap pla > 120 fotogrames | ✅ | `src/lib/beats.test.ts` sobre `CUTS` |
| Tots els textos surten de `src/copy.ts` | ✅ | `src/copy.test.ts` (verificat que falla amb un text escrit a mà) |
| Cap text fora de la zona segura | ✅ | `out/full_contactes_safezone.png`: només en surten el mòbil i la mascota (decoració, permès) |
| Esborrany a mitja resolució | ✅ | `out/esborrany_f1.mp4` |

## Què hi ha a la F1
- Els 7 blocs amb el temps definitiu; transicions simples: escombrada cap amunt (B1→B2), una foto per temps (B2), zoom a través del mòbil (B3→B4), escombrada diagonal maragda (B4→B5), blocs de color en diagonal de 12° en 8 fotogrames (5a→5b→5c), monedes que cauen en temps (B6a), eslògan paraula per temps (B7).
- B3b: ara el mòbil creix des de dalt (1,15 → 1,6) i el titular queda visible. Les notes «Dades d'exemple» s'han mogut sota el titular.
- Components separats: Phone, Mascot, KineticText, Counter, Chip, Coin, PhotoBeat, SafeZone i Bits (Note, Logo, DiagonalWipe).

## Estructura
- `src/Root.tsx` → **Trailer30** (1080 × 1920, 30 fps, 900 f; prop `debug` = zona segura).
- `src/Trailer30.tsx`: 7 `<Sequence>` segons `BLOCKS`; carrega Inter i Fraunces abans de renderitzar.
- `src/scenes/B1Hook … B7Close.tsx` · `src/components/*` · `src/lib/beats.ts` (graella, `BLOCKS`, `CUTS`) · `src/lib/springs.ts` · `src/theme/tokens.ts` · `src/copy.ts`.
- Scripts: `scripts/capture-app-v6.mjs` · `scripts/keyframes.mjs [--debug]` · `npm test`.

## Pendent per a la F2
1. **Mascota**: portar-la des de `referencia/app-v6/app.js` (v.6), dependent del fotograma, amb els 8 estats i una composició «Mascota». Ara és un requadre discontinu.
2. **Pantalles dins del mòbil**: refer-les com a components (posicions a ±2 px de les captures v.6). La targeta «Itinerari termal de Caldes» i els xips del xat han de sortir del mòbil a mida gran (B3b).
3. **B4**: les 3 targetes esglaonades a f450 i la mascota caminant sobre la línia de punts.
4. **B5**: 12 fulles en arc (5b) i icones de patrimoni que reboten (5c).
5. **B6b**: transformació monedes → autobús · bossa · targeta i la pantalla «Canvi fet!» (encara no capturada a la v.6).
6. **B7**: l'animació de càrrega real de la v.6 en lloc del logo que creix.
7. **Fotos reals** (b2_01…b2_08, b7_mirador) amb `credits.json`.

## Riscos
- La mascota dins d'`app.js` (626 KB, minificat) és la feina més llarga.
- Sense fotos amb llicència, la verificació 8 falla. Sense música, la F3 no es tanca.
- Git sense nom ni correu: no hi ha commits per fase.
- El primer esborrany va sortir en `yuvj420p`; ara `remotion.config.ts` força `yuv420p` (es comprovarà a la F4).

## Preguntes obertes
1. Les 17 fotos de `public/photos/candidates/` i els 7 clips de dron són teus?
2. Xips de B4: filtres reals de la v.6 (Natura · Història · A peu · Amb nens · Menys de 2 h)?
3. Música: Pixabay (120 BPM, sense Content ID) o SynthFlow?
