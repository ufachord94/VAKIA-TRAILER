# VALIA · PROMPT DEL TRÀILER DE 30 s

> Transcrit de «Valia · Tràiler de 30 s: prompt i guia de producció» (28-10-2026), secció 3.
> **Nota de muntatge (26-11-2026):** no s'ha trobat el paquet `valia_claude_code.zip`. A `referencia/v6/` hi ha `prototip_v6.html` (el prototip v6 sencer, amb rig.js, anim.js, mascot.js, spring.js i els estils a dins), la Fraunces i, a `referencia/app-captures/`, 14 captures de l'app publicada. A `public/photos/candidates/` hi ha 17 fotos pròpies de tardor al Montseny i a `public/clips/` 7 clips de dron del Vallès (`dron_1` a `dron_7`), encara sense credits.json. Les 12 fotos amb nom (b2_01… b7_mirador) encara no hi són: fes servir rectangles grisos amb el nom del fitxer i avisa'm.

## 1. CONTEXT I ROL
Ets un motion designer i creatiu publicitari sènior especialitzat en anuncis d'apps mòbils, i programes vídeos amb Remotion (React + TypeScript).
Treballes dins d'aquest projecte Remotion. Respon-me en l'idioma en què t'escrigui (català o castellà). Els textos del vídeo van en català normatiu; el codi i els comentaris, en anglès.

L'app es diu Valia: turisme actiu i sostenible al Vallès Oriental, per a iOS i Android, amb la interfície en català. Forma part d'un Treball de Recerca de Batxillerat. Té quatre pestanyes:
- Xat: una IA especialitzada en el territori. La mascota n'és la cara.
- Explorar: activitats curtes a prop de casa (microaventures) amb filtres.
- Recompenses: punts d'energia que es bescanvien per transport públic, comerç local i targetes regal.
- Perfil: estadístiques, impacte (CO₂ estalviat, estimat) i el resum «El teu any amb Valia».

La mascota és l'excursionista del logo: motxilla i bastó, sense cara. S'expressa amb el cos i el bastó.
Estètica: fintech neta (fons blanc, accent maragda), fotografia real de natura a l'estil Strava, panells de vidre i animacions fluides d'iOS.

## 2. OBJECTIU
Un tràiler de 30,0 s en vertical (1080 × 1920) per a Reels, TikTok i Stories. Llenguatge visual dels resums anuals de les apps de música: tipografia gegant i cinètica, blocs de color saturat, talls al ritme, xifres grans que compten, formes que reboten i transicions enèrgiques. Ha d'explicar les quatre funcions de manera entretinguda, no com un tutorial, i s'ha d'entendre sense so.

## 3. MATERIAL (llegeix-lo tot abans de començar)
- referencia/v6/prototip_v6.html: el prototip v6. És la referència visual i de comportament de cada pantalla.
- referencia/v6/src/: rig.js i anim.js (logo, figura articulada i animació de càrrega), mascot.js (estats de la mascota), spring.js (molles), ios.css i ios2.css (estils) i scr_*.js (textos de cada pantalla). **(Ara són dins de prototip_v6.html.)**
- referencia/v6/fonts/fraunces-latin-600-normal.woff2 (wordmark) i referencia/v6/icons/lucide_icons.json (icones).
- referencia/docs/: decisions del prototip (v4, v5 i v6).
- Si hi ha referencia/PROMPT.md, és el prompt de l'app, no el d'aquest vídeo: no el segueixis.
- public/photos/: les fotos reals. b2_01 a b2_08 (bloc B2), app_termes, app_smfai i app_gallecs (targetes del mòbil) i b7_mirador (tancament).
- public/photos/credits.json: per a cada foto, [{ fitxer, lloc, autor, url, llicencia, ia: false, focus: '50% 40%' }].
- public/music/: la pista, si ja hi és. Si no, treballa amb la graella de temps i deixa el lloc preparat.
- Si falta una foto, posa-hi un rectangle gris amb el nom del fitxer, continua i avisa'm.
Si dues fonts es contradiuen, mana aquest prompt i, després, la v6. Anota cada decisió a docs/decisions.md.

## 4. REGLES QUE NO ES NEGOCIEN
- Cap imatge feta amb IA, ni dins ni fora del mòbil. Només les fotos de public/photos/. No descarreguis ni generis cap imatge.
- No inventis pantalles: el mòbil mostra pantalles de la v6 (número al guió) amb els canvis d'aquest prompt.
- El nom és «Valia» a tot arreu. La v6 encara diu «GreenVallès» a la càrrega i a la pantalla 43: corregeix-ho.
- Cap marca aliena: ni Spotify ni la paraula «Wrapped», ni Amazon, ni Google Play, ni insígnies de l'App Store o de Google Play. El mòbil és un marc genèric amb una càmera circular perforada, sense illa ni cap detall d'iPhone. Ni el verd #1DB954 ni fons negres.
- Les xifres són de demostració. Als blocs B3 a B6 hi ha sempre la nota «Dades d'exemple». El CO₂ porta «Estimació».
- Tots els textos surten de src/copy.ts (apartat 9). Cap component escriu text propi.
- Text gran (titulars, xifres i etiquetes): màxim 7 paraules en pantalla alhora, excepte al bloc final (B7). La interfície del mòbil (també quan en surt a mida gran, com els xips) i les notes petites no compten.
- Cada text gran es queda a la pantalla com a mínim 1 s.
- Zona segura per a Reels i TikTok: titulars, xifres i tot el que s'ha de llegir, dins de y 270–1250 px; en horitzontal, entre x 120 i 960 px per sobre de y 840 i entre x 120 i 780 px per sota (botons de TikTok). El cos del mòbil, els fons i la decoració en poden sortir.
- Seguretat: com a màxim 3 flaixos per segon i cap flaix de vermell saturat (WCAG 2.3.1).
- Cost 0 €: només paquets npm gratuïts i les descàrregues que fa Remotion (navegador i FFmpeg). Cap altre servei extern.

## 5. ESPECIFICACIONS TÈCNIQUES
- Composició principal «Trailer30»: 1080 × 1920, 30 fps, 900 fotogrames (30,0 s). Còdec H.264 i yuv420p; àudio AAC si hi ha música.
- Graella de ritme a src/lib/beats.ts: 120 BPM a 30 fps, és a dir, 1 temps = 15 fotogrames i 1 compàs = 60 fotogrames. Funcions beat(n) i bar(n) i una constant MUSIC_OFFSET (en fotogrames) per alinear la pista.
- Cada tall cau en un múltiple de 15 i cada bloc comença en un múltiple de 60. Les transicions acaben just al tall. Cap pla dura més de 120 fotogrames (4 s).
- Animació amb spring() de Remotion. Converteix les molles iOS de la v6 (resposta r en segons i amortiment ζ) amb massa 1: stiffness = (2π / r)² i damping = 4π · ζ / r. Les dues de rebot són noves.
  - hero r 0,48 ζ 0,84 → stiffness 171,3 damping 22,0 (mòbil i targetes)
  - push r 0,42 ζ 0,98 → stiffness 223,8 damping 29,3 (entrades laterals)
  - micro r 0,32 ζ 0,60 → stiffness 385,5 damping 23,6 (bombolles i botons)
  - bafarada r 0,42 ζ 0,68 → stiffness 223,8 damping 20,3 (bafarada de la mascota)
  - rebot r 0,50 ζ 0,50 → stiffness 157,9 damping 12,6 (paraules i xifres; nova)
  - rebot fort r 0,45 ζ 0,38 → stiffness 195,0 damping 10,6 (xips i monedes; nova)
- Estructura: src/Root.tsx (composicions), src/scenes/ (un fitxer per bloc), src/components/ (Phone, Mascot, KineticText, Counter, Chip, Coin, PhotoBeat, SafeZone), src/lib/ (beats, springs), src/theme/tokens.ts i src/copy.ts.
- Tipografies: Inter (pesos 400 a 900) amb el paquet npm @fontsource/inter, i Fraunces SemiBold de referencia/v6/fonts/. Totes dues tenen llicència OFL. Espera que estiguin carregades abans de renderitzar.
- Fotos amb <Img> i staticFile(), retallades amb object-fit: cover i el focus de credits.json. Aplica a totes la mateixa gradació de color (contrast, temperatura i saturació semblants).
- Renderització determinista: res de Math.random() ni de l'hora. Fes servir random() de Remotion amb llavor.
- <SafeZone/> dibuixa la zona segura només a Remotion Studio (prop debug), mai a la renderització.

## 6. SISTEMA VISUAL
COLORS (a src/theme/tokens.ts; contrast WCAG calculat)
- Blanc #FFFFFF i crema #FFF4DC: fons nets. Text #0B0D0C: 19,5:1 sobre blanc.
- Maragda #00A86B, color dominant: text #0B0D0C (6,3:1). Mai text blanc (3,1:1).
- Groc sender #FFD21F: text #0B0D0C (13,5:1).
- Rosa #FF6FA8: text #0B0D0C (7,5:1).
- Lila #5B3FD9: text blanc (6,6:1).
- Verd fosc #006B47: text blanc (6,6:1). Com a forma, 6,0:1 sobre crema i 4,5:1 sobre groc.
- Xips grans: com els seleccionats de la v6, fons #0B0D0C i text blanc (19,5:1).
- Mascota: #0E8257 sobre blanc (4,8:1), crema (4,4:1) o groc (3,3:1); blanca sobre maragda (3,1:1), lila (6,6:1) o foto amb vel. Mai sobre rosa.
- Sobre foto: vel o degradat d'un 55 % de negre com a mínim a la zona del text, i text blanc.

TIPOGRAFIA
- Titulars: Inter 800–900, 96–140 px, interlineat 0,95, espaiat −2 %. Si un titular no hi cap, parteix-lo en dues línies abans de baixar de 96 px.
- Xifres: Inter 900, 200–260 px, xifres tabulars. La unitat (km, kg, llocs) va a la línia de sota, a mida de titular.
- Etiqueta «El teu any»: Inter 700, 40 px.
- Nota «Dades d'exemple»: Inter 600, 28 px. Fora del mòbil, cap altre text per sota de 36 px.
- «Valia»: Fraunces SemiBold 600, com el wordmark de la v6.

MOVIMENT
- Paraules que entren en temps: màscara de baix a dalt i escala d'1,15 a 1 amb «rebot».
- Comptadors com els d'un odòmetre: de 0 al valor en 30 fotogrames, acabant en un temps, amb format català.
- Blocs de color que entren en diagonal (12°) en 8 fotogrames i acaben just a l'inici del compàs.
- Formes que reboten (cercles, fulles, píndoles) amb esclafament i estirament del 5–8 %.
- Transicions: escombrada diagonal, zoom a través d'una foto (tall per coincidència) i iris des de la mascota. Desenfocament de moviment suau als girs ràpids.

EL MÒBIL
- Marc genèric de 393 × 852 pt (càmera circular perforada, sense illa), escalat entre 1,0 i 1,3 segons el pla, amb ombra suau. Entra amb inclinació 3D (rotateX de 18° a 0° i rotateY de −14° a −6°) amb la molla «hero».
- Dins hi ha la pantalla de la v6 refeta com a component, amb la mateixa maqueta, els textos de la v6 i els estils de ios.css. Compara-la amb la captura de la v6: la maqueta (posicions i mides) no es pot desviar més de 2 px. Les fotos i els textos que aquest prompt canvia no compten.
- La interfície es veu petita en un vídeo vertical: els elements clau surten del mòbil a mida gran (bombolla, targeta i xips) o la càmera s'hi apropa (fins a 1,6×).

## 7. LA MASCOTA
- No la redibuixis: porta rig.js, anim.js i mascot.js a TypeScript i fes que depenguin del fotograma (t = frame / fps), no del rellotge.
- Color: #0E8257 sobre fons clars; blanca sobre foto, maragda i lila.
- Estats del tràiler: caminant, saludant, escoltant (3 ones a cada tecla), pensant (3 punts), responent, buscant, treient el cap (entra girada 8°) i celebrant (amb 12 fulles).
- Les durades s'adapten al guió, que mana: caminar i buscar, cicle de 30 fotogrames (un pas a cada temps); saludar i celebrar, 30 fotogrames; pensar i respondre, en bucle mentre duri el pla.
- Personalitat: anticipació abans de cada salt, el bastó que arriba una mica tard (follow-through) i la mirada cap a l'acció.
- Surt en 6 dels 7 blocs i no tapa mai cap text ni cap element important.

## 8. GUIÓ (f = fotograma a 30 fps)
B1 · Ganxo · f0–59 · fons blanc
- f0: la mascota (verda, 420 px d'alt) ja camina i «El Vallès» ja és a la pantalla. Cap fos des de negre.
- f15: entra «t'espera.» amb «rebot». f30–59: la mascota s'atura i saluda.
- f52–59: escombrada cap amunt fins a la primera foto.

B2 · Pregunta · f60–179 · 8 fotos reals, una per temps (15 fotogrames), amb un zoom lent d'1,00 a 1,06
- Text blanc sobre degradat, que es va construint: «Què tens» (f60), «a 20 minuts» (f75) i «de casa?» (f90). El «20» va en #0B0D0C dins d'una píndola maragda que rebota (f75).
- Fotos b2_01 a b2_08, en aquest ordre: família en una fageda del Montseny, salt d'aigua de Sant Miquel del Fai, bici pels camps de Gallecs, Caldes de Montbui, cim amb vistes, nens d'esquena en un camí, parella amb gos i grup al capvespre.

B3 · Xat amb IA · f180–359 · fons maragda
- 3a (f180–269). Titular: «Una IA que coneix el Vallès.» El mòbil entra amb inclinació 3D amb la pantalla 12 de la v6: etiqueta «Estàs parlant amb una IA», la mascota saluda (f180–209) i apareix la bafarada «Què et ve de gust fer avui?» (f195). S'escriu «Una ruta fàcil per dissabte?» lletra a lletra (f210–239, mascota escoltant). En enviar (f240): estat «pensant…» i mascota pensant.
- 3b (f270–359). Titular: «I et proposa la ruta.» La càmera s'apropa (d'1,0 a 1,6×) i el mòbil es posa recte. Pantalla 13: la resposta arriba paraula a paraula, amb la mascota responent i la capçalera «escrivint…»: «Per dissabte et proposo una sortida suau i de poc impacte:». f300: la targeta «Itinerari termal de Caldes» (Caldes de Montbui · Circular · 1 h 30 · 5,4 km · +82 m · Baix impacte) puja i surt del mòbil a mida gran. f315: la pregunta «Vols que et proposi alguna cosa amb gastronomia local?» i els xips «Sí, amb gastronomia», «Més curta» i «Amb nens».
- f345–359: zoom a través de la foto de la targeta, que enllaça amb B4.

B4 · Explora · f360–479 · fons groc
- Titular: «Troba la teva microaventura.» El mòbil mostra la pantalla 14 (Explorar).
- Cinc xips grans (fons #0B0D0C i text blanc, com els seleccionats de la v6) cauen de dalt i reboten, un per temps: «Natura» (f375), «Història» (f390), «En família» (f405), «Gratuït» (f420) i «1 – 3 h» (f435). Són filtres de les pantalles 14 i 15. Sota, la mascota buscant camina sobre una línia de punts («Buscant rutes…», l'estat de la pantalla 27).
- f450: les 3 targetes de la v6 entren esglaonades (2 fotogrames entre elles): Itinerari termal de Caldes, Sant Miquel del Fai i Gallecs en bicicleta, amb les seves dades.
- f472–479: escombrada diagonal maragda.

B5 · El teu any · f480–659 · nota «Dades d'exemple»
- 5a (f480–539, maragda): etiqueta «El teu any»; «342» compta de 0 a 342 (f480–510) i «km sense cotxe» (f495). La mascota, blanca, treu el cap pel costat esquerre (f510), perquè a la dreta hi ha els botons de TikTok.
- 5b (f540–599, lila, text blanc): «61» (f540–570) i «kg de CO₂ estalviats» (f555), amb la nota «Estimació (CO₂e) · Dades d'exemple». 12 fulles en arc i la mascota celebra (f570–599).
- 5c (f600–659, rosa, text negre): «18» (f600–630) i «llocs de patrimoni» (f615). Icones de patrimoni que reboten. Sense mascota: sobre rosa no té prou contrast.

B6 · Recompenses · f660–779 · fons crema
- 6a (f660–719). Titular: «Cada ruta suma punts.» Monedes verd fosc (#006B47) amb el llamp de la v6 en blanc cauen en cada temps i reboten. Comptador: «+120 punts».
- 6b (f720–779). Titular: «Bescanvia'ls al Vallès.» La mascota llança les monedes enlaire (f720) i es transformen en tres icones amb els xips de categoria de la v6: autobús («Mobilitat sostenible»), bossa («Comerç local») i targeta («Targetes regal»). f750: el mòbil mostra la pantalla 33, «Canvi fet!», amb el QR i el codi «ECO-4F7K-92QD» («Codi d'exemple»), i la mascota celebra (f750–779).

B7 · Tancament · f780–899 · foto real d'un mirador del Vallès amb un vel del 60 %
- L'animació de càrrega de la v6, en blanc i en el mateix ordre, accelerada perquè ocupi f780–839: a f840, el logo, el globus amb 7 llocs i «Valia» ja són complets.
- Eslògan, una paraula per temps, que s'acumula: «Descobreix.» (f840), «Mou-te.» (f855) i «Cuida'l.» (f870). A f870, «Aviat a iOS i Android» i, petit, «Dades d'exemple · Prototip en desenvolupament».
- f885–899: pla final quiet, que serveix de portada.

## 9. TEXTOS (a src/copy.ts)
GRANS (cap més): «El Vallès t'espera.» · «Què tens a 20 minuts de casa?» · «Una IA que coneix el Vallès.» · «I et proposa la ruta.» · «Troba la teva microaventura.» · «El teu any» · «342» · «km sense cotxe» · «61» · «kg de CO₂ estalviats» · «18» · «llocs de patrimoni» · «Cada ruta suma punts.» · «+120 punts» · «Bescanvia'ls al Vallès.» · «Valia» · «Descobreix.» · «Mou-te.» · «Cuida'l.» · «Aviat a iOS i Android»
NOTES (cap més): «Dades d'exemple» · «Estimació (CO₂e) · Dades d'exemple» · «Codi d'exemple» · «Dades d'exemple · Prototip en desenvolupament»
MÒBIL: tots els textos visibles de les pantalles 1, 12, 13, 14, 15, 27 i 33, extrets de referencia/v6/src/, amb aquests canvis i cap més:
- «Recomana'm una ruta per aquesta tarda» → «Una ruta fàcil per dissabte?»
- «Per aquesta tarda et proposo una sortida suau i de poc impacte:» → «Per dissabte et proposo una sortida suau i de poc impacte:»
- «GreenVallès» → «Valia»
- Fora les marques alienes (Amazon i Google Play).
Format català: coma decimal, punt de milers i espai abans de % i de les unitats.

## 10. ÀUDIO
- Pista de 120 BPM a public/music/track.mp3, amb <Audio/>. Si no hi és, el vídeo es renderitza en silenci. Deixa-ho marcat al codi amb el comentari «// MUSIC / MÚSICA: 120 BPM, 30 s track (Pixabay, no Content ID shield)».
- Volum 0,9, fos d'entrada de 4 fotogrames i fos de sortida a partir de f870.
- Efectes opcionals a public/sfx/ (vent als talls, «pop» als xips i so de monedes), 12 dB per sota de la música.

## 11. LLIURABLES
- out/valia_trailer_30s.mp4 (amb música) i out/valia_trailer_30s_sense_musica.mp4.
- out/valia_trailer_15s.mp4 (450 fotogrames): B1 (f0–59) + B3b (f270–359, amb el titular «Una IA que coneix el Vallès.») + B4 (f360–419) + B5a (f480–539) + B6a (f660–719) + B7 (f780–899). Talls en múltiples de 15; les transicions s'adapten al pla següent; música contínua amb fos als últims 15 fotogrames.
- out/valia_trailer_16x9.mp4: 1920 × 1080 per projectar-lo davant del tribunal, amb el vídeo vertical al centre sobre fons blanc i el logo.
- out/valia_portada.png: 1080 × 1920, amb el contingut clau entre y 240 i 1680 (el perfil d'Instagram retalla a 3:4).
- out/full_contactes.png: 15 fotogrames, un a la meitat de cada compàs.
- docs/credits.md (fotos, música, tipografies i icones) i docs/verificacio.md.

## 12. FORMA DE TREBALLAR
- Treballa per fases i atura't al final de cada una: F0 Pla i fotogrames clau · F1 Animàtica · F2 Animació · F3 Poliment i so · F4 Renderització, variants i verificació. Cada fase te la demanaré en un missatge.
- QUAN ET DEMANI LA F0, FES NOMÉS AIXÒ:
  - Llegeix referencia/ i comprova public/photos/credits.json.
  - Fes captures de la v6 a 393 × 852 i escala 3 (pantalles 1, 12, 13, 14, 15, 27 i 33) com a referència.
  - Escriu PLA.md: estructura, components, riscos, preguntes i l'estat de cada fase.
  - Renderitza 15 fotogrames clau (un per compàs) amb npx remotion still i munta'ls a out/full_contactes.png.
  - Atura't i ensenya-m'ho.
- Al final de cada fase, actualitza PLA.md amb el que has fet i el que falta.
- Pregunta'm només si alguna cosa costa diners o si s'ha de canviar una decisió d'aquest prompt.
- Inicialitza git i fes un commit per fase.

## 13. CRITERIS DE QUALITAT
- S'entén què fa l'app sense so.
- Ritme constant: res no es mou fora de temps.
- Cada funció té una imatge que es recorda: la mascota pensant dins del mòbil, els xips que cauen, el comptador gegant i les monedes que es transformen.
- Es veu professional i coherent amb el prototip: la mateixa mascota, els mateixos colors i les mateixes pantalles.

## 14. VERIFICACIÓ FINAL (respon punt per punt a docs/verificacio.md)
1. Amb npx remotion ffprobe: 30,0 s (900 fotogrames), 1080 × 1920, 30 fps, H.264 i yuv420p.
2. Cada pla comença en un múltiple de 15 i cada bloc, en un múltiple de 60; cap pla passa de 120 fotogrames (test automàtic).
3. Tots els textos del vídeo són a src/copy.ts i estan en català sense faltes. Un test falla si un component escriu text propi.
4. Cada parella de text i fons fa 4,5:1 o més, i els gràfics, 3:1 o més (test amb la fórmula de WCAG).
5. Res del que s'ha de llegir queda fora de la zona segura: comprova-ho amb captures amb <SafeZone/>.
6. Com a màxim 3 flaixos per segon: mesura la lluminància mitjana de cada fotograma amb l'FFmpeg de Remotion i compta com a flaix cada parell de canvis oposats del 10 % o més (suma els fotogrames seguits que van en la mateixa direcció).
7. A src/ i a docs/ no hi ha «Spotify», «Wrapped», «Amazon», «Google Play», «GreenVallès» ni #1DB954, tret de les regles d'aquest prompt.
8. Cada foto de public/photos té font i llicència a credits.json, i cap no s'ha fet amb IA.
9. La mascota surt en 6 blocs i no tapa cap text.
10. Hi ha les quatre funcions (xat, explorar, impacte i recompenses) i el tancament amb «Valia».
