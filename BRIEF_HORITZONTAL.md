# Valia · Tràiler horitzontal 30 s — brief (26-11-2026)

> Substitueix el format vertical de PROMPT_TRAILER.md. Es mantenen les regles que no es negocien: pantalles i dades de la **app v.6 publicada**, textos en català des de `src/copy.ts`, «Dades d'exemple» a les xifres, cap marca aliena, cap imatge feta amb IA, màxim 3 flaixos per segon.

## Decisions de l'usuari
- **Format**: 1920 × 1080, 30 fps, **30,0 s (900 fotogrames)**, 120 BPM (1 temps = 15 f).
- **Referències de moviment**: el vídeo de Spotify 2.0 i el de Duolingo (`Mi estilo/referencias/ritmo-tiktok/`). Se'n pren el ritme, els canvis d'escena i la idea; mai el logo, els textos ni els colors.
- **Fons**: el **mode fosc de la pròpia app v.6** (#0D1210 / #141B18) amb l'esmeralda que brilla. Substitueix la regla «Mai fons negre amb verd»; el verd #1DB954 continua prohibit.
- **Clips de dron**: sí, amb el text «Vallès Oriental» i sense llocs ni xifres concretes.
- **Eina**: Remotion (el projecte ja té la graella de ritme, els tests i les captures v.6).
- **Skills**: reference-to-motion, launch-video, oversized-cursor; remotion-best-practices per construir.

## Desglossament de les referències
- **Ritme**: plans de 1,5–3 s; la càmera mai està quieta.
- **Canvi**: Spotify canvia de pestanya amb un xip que s'il·lumina i entra dins dels elements amb desenfocament de moviment; Duolingo enllaça totes les escenes amb **una línia de llum**.
- **Tipus**: frases curtes que entren paraula a paraula amb desenfocament, paraula clau en color; xifres gegants que compten; subratllat de colors.
- **Color i llum**: fons gairebé negre, un accent que brilla, panells de vidre fosc.
- **La idea**: un sol camí que recorre totes les funcions fins al logo.

## Look
Fons #0D1210 · panells #141B18 / vidre rgba(13,18,16,.78) · accent esmeralda #00A86B amb brillantor menta #5FD3A2 / #3DDC97 · text #F2F5F3 · Fraunces 600 (títols i «Valia») · Inter 400–900 (text i xifres). Moviment amb les molles de la v.6; el cursor gran (oversized-cursor) entra des de fora i cada clic provoca la següent escena.

## La idea per a Valia
**La ruta de llum**: un sender esmeralda brillant que recorre el tràiler pestanya a pestanya (Inici → Xat → Explorar → Perfil → Recompenses) i acaba al logo.

## Guió (16:9 · 30 s)
| # | Temps | Escena | Què es veu | Text |
|---|---|---|---|---|
| 1 | 0–3 s | ARRENCADA | La ruta de llum es dibuixa, esclata i apareix l'excursionista; «Valia» amb subratllat | «Valia» |
| 2 | 3–7 s | EL VALLÈS | Clip de dron a pantalla completa amb la ruta dibuixada a sobre | «El Vallès t'espera.» · «Vallès Oriental» |
| 3 | 7–11 s | XAT | Pantalla v.6 en vidre; el cursor clica «Xat», s'escriu la pregunta i la targeta de Caldes surt a mida gran | «Una IA que coneix el Vallès.» · «1 h 30 · 5,4 km · +82 m» |
| 4 | 11–15 s | EXPLORAR | Clic a «Explorar»; els filtres s'encenen un a un units per la ruta | «Troba la teva microaventura.» · Natura · Cultural · Història |
| 5 | 15–18 s | EN RUTA | Segon clip de dron | «Què tens a 20 minuts de casa?» |
| 6 | 18–23 s | EL TEU ANY | Clic a «Perfil»; xifres gegants que compten | «342 km sense cotxe» · «61 kg de CO₂» · «18 llocs» · *Dades d'exemple* |
| 7 | 23–26 s | RECOMPENSES | Clic a «Recompenses»; l'anell de 1.240 punts s'omple i les monedes es tornen Mobilitat i Comerç local | «Cada ruta suma punts.» |
| 8 | 26–30 s | TANCAMENT | «Descobreix. Mou-te. Cuida'l.» amb subratllat de colors; la ruta acaba al logo | «Aviat a iOS i Android» · *Prototip en desenvolupament* |

## Estat (26-11-2026)
- Estils provats (10 s): A Neó · B Vidre · C Editorial (`out/estils/`). **Triat: A · Neó.**
- **Esborrany complet**: composició `Trailer16x9` → `out/esborrany_16x9.mp4` (30,0 s, 900 f, 1920 × 1080, H.264 yuv420p).
- Notes de l'usuari aplicades: dada del TR al primer dron (els **7 llocs emblemàtics** del globus de la v.6 i les **12 activitats** d'Explorar), **franges de cinema** de l'estil C als clips de dron, **cursor** amb trajectòria corba, inclinació i desenfocament de moviment, i **mòbil en 3D** que gira i flota entre els segons 6 i 11, amb les bafarades del xat que en surten.
- Mascota i animació de càrrega: codi original de la v.6 (`src/vendor/valia-v6.js`), mogut fotograma a fotograma.
- Pendent: música i efectes (F3), revisió final i variants.

## Versió 2 (26-11-2026) · `Indicaciones_video_Valia.docx` + referència Amazon
- Composició `TrailerV2` → `out/trailer_v2.mp4` (40,0 s, 1200 f, 1920 × 1080).
- Apertura de pel·lícula (la fulla omple la pantalla → logo → «Valia» → l'excursionista celebra) · dron 1 amb «Gairebé el 50 % del Vallès Oriental és bosc», sense la línia del camí · recorregut real de l'app (gravació retallada al mòbil): pregunta al xat amb zoom asimètric i fons desenfocat → resposta amb les dues rutes que volen en 3D → fitxa → clic a «Iniciar ruta» → mapa inclinat a pantalla completa + mòbil amb el cronòmetre · dron 2 «1978 · Reserva de la Biosfera de la UNESCO» · Explorar, El teu any, Recompenses (empenta a «Canvi fet!») amb el mòbil en moviment · tancament amb l'eslògan subratllat i el logo.
- Menys text a pantalla: hi haurà veu en off. Fonts de les dades a `docs/fonts-dades.md`.

## Versió 3 (28-11-2026) · Indicaciones_video_Valia_revision2.docx
- Composició `TrailerV3` → `out/trailer_v3.mp4` (64,0 s, 1920 f). Ritme més pausat, temps de lectura.
- Portada: la fulla → l'excursionista blanc arriba caminant, saluda, celebra → logo «Valia».
- Mòbil realista (banda de titani, gruix, botons, reflex del vidre, ombra de contacte) i càmera a l'estil Amazon (cops ràpids amb desenfocament + derives lentes).
- Mascota guia als laterals amb les bafarades reals del tutorial (Xat, Explorar, Perfil).
- Mapa satèl·lit nou: ortofoto ICGC + traçat real PR-C 9.1, estil del mòdul valia-mapes.
- Recompenses sense el canvi de codi. Tancament en una sola línia centrada.

## Versió 4 (28-11-2026) · Cambios 3.pdf
- Composició `TrailerV4` → `out/trailer_v4.mp4` (55 s).
- Cursor de la gravació eliminat (mà, fletxa i mà d'arrossegar); el cursor gran del tràiler es manté.
- Portada més curta (6,5 s) amb l'excursionista corrent alegre (salts, inclinació, pols).
- Dron 1 = el ganxo: bosc nou, 50 % gegant i «39 municipis | 735 km²» com a xifres d'anunci, sense caixes.
- Mòbil més dinàmic a totes les escenes (cops de càmera, primers plans, peces que surten volant).
- Mapa com la versió 3, més nítid (zoom 18) i amb el cronòmetre de la ruta.
- Dron 2 amb el dada del TR (IIT): 1.085.845 pernoctacions, 2,5 per habitant.
- Tancament: posta de sol dins de les lletres «Descobreix. Mou-te. Cuida'l.», que s'obren cap al logo.
- Clips de dron que duren tota l'escena (cap no es congela).

## Versió 5 (30-11-2026) · CAMBIOS APP.pdf + Cambios_trailer_Valia.pdf
- Composició `TrailerV5` → `out/trailer_v5.mp4` (55 s, **3840 × 2160**, CRF 17; render amb `--scale=2`).
- 1 Portada sense el terra de punts ni la pols: només una ombra suau sota els peus.
- 2 La mascota treu el cap pel costat dret, saluda i diu «Hola! Som-hi?» (entra i surt en 0,5 s), sota el logo.
- 3 Dron 1 amb l'original 4K (`v5_forest4k.mp4`), sense zoom ni retall.
- 4 Mapa sencer i quiet (ortofoto z17 amb tot el PR-C 9.1); només la càmera gira lentament (±7°); el mòbil al costat.
- 5 Dron 2 escurçat a 5 s (`v5_lake.mp4`), tallat abans que el dron giri a la dreta.
- 6 Textos fora de la mascota, el mòbil i les targetes; fonts a baix a la dreta; marge ≥ 90 px.
- 7 «El teu any»: les 4 targetes senceres (retall exacte amb `scripts/tiles.py`, cantonades arrodonides), ~13 % més grans, en graella 2 × 2.
- 8 Eslògan nou «Surt. Explora. Suma.» (el de la presentació) en colors sòlids de Valia (esmeralda #16C083, menta #5FD3A2, groc #FFD21F), sense imatge dins ni línies; la posta de sol només apareix després.
