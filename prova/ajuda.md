# Manual de Fita

<!--
Aquest fitxer és el manual que surt a «Pregunta a Fita» (Configuració → Ajuda).
Format de cada tema:
  ## Títol
  paraules: sinònims i paraules en altres idiomes que l'usuari pot escriure (no es mostren)
  porta: acció del botó «Porta-m'hi» (opcional): cerca, nova, gpx, obre, capes, camins, nav, mes, tour,
         vista:vlib|vmet|vconf|vfit|vseg|v112|vguio|vedit, conf:<id de la secció de Configuració>
  Text en markdown senzill: paràgrafs, llistes «1.» i «-», **negreta**.
Quan canvieu una eina, actualitzeu-ne el tema i afegiu-la a «Novetats» (a sota de tot),
i feu el mateix canvi a les traduccions: ajuda.es.md, ajuda.en.md, ajuda.fr.md i ajuda.it.md.
-->

## Primers passos
paraules: començar, inici, com funciona, què és, tutorial, ajuda, guia, empezar, start, help, visita guiada
porta: tour
Fita serveix per preparar rutes de muntanya i seguir-les sobre el terreny. El més habitual és:
1. **Crear una ruta** (o carregar-ne una en GPX).
2. Revisar-la al mapa: temps, desnivell, plans B, meteo, seguretat.
3. **Navegar**-la el dia de la sortida: l'app et diu on ets i t'avisa si et desvies.
Per fer un tomb pels botons principals, toca «Porta-m'hi» i començarà la visita guiada.

## Buscar un lloc, un cim o un poble
paraules: cercar, buscar, cercador, cim, pic, poble, muntanya, lloc, zona, anar a, buscador, lugar, pueblo, cima, search, place, peak
porta: cerca
Al mapa principal, escriu el nom al cercador de dalt (per exemple «Pedraforca» o «Montserrat»). Surten primer els cims i els massissos, i després els pobles.
Toca un resultat i el mapa hi va. A l'editor de rutes també hi ha la lupa, a la dreta.

## Crear una ruta nova
paraules: waypoints, wpt, kml, punts, crear, nova, nou, fer una ruta, dibuixar, traçar, planificar, ruta nueva, crear ruta, new route, draw, plan
porta: nova
1. Al mapa, sense cap ruta oberta, cerca el lloc (p. ex. «Aneto») i toca **+** → **Dibuixar una ruta aquí**: l'editor s'obre allà mateix. També ho tens a **Rutes → + Nova ruta**.
2. A l'editor, la lupa de la dreta busca un altre lloc; també pots moure el mapa.
3. Amb **Dibuixar**, tria si comences **Des de la sortida** o **Des del cim** (primer toques on vols arribar i després on surts).
4. Toca el mapa per anar afegint punts. Amb **Pels camins** la ruta segueix els camins sola; toca aquest botó per passar a **A mà**, que fa línies rectes entre els punts.
5. Quan acabis, toca **Desar** i posa-li nom. L'app calcula temps, desnivell, punts de pas i plans B (si no els vols, desmarca-ho a **⋯ → Nom, data i hores**).
També pots començar carregant un GPX amb **+ Nova ruta → Carregar un GPX**.

**Carregar waypoints** (GPX, KML o WPT de TwoNav/CompeGPS i OziExplorer, per exemple els punts que et passa un client): **+ Nova ruta → 📍 Carregar waypoints**, o a l'editor **⋯ → Carregar waypoints**. A l'ordinador, també pots arrossegar el fitxer a sobre del mapa (si només té waypoints). Surten com a marques amb el nom: toca **Connectar-los automàticament** (la ruta hi passa en l'ordre del fitxer, pels camins) o ves-los tocant tu (la ruta hi va exacta). En desar, els waypoints per on passa la ruta són punts de pas amb el seu nom; els altres es queden com a punts d'interès al mapa. Els pots canviar de nom o treure a **Punts de pas → Waypoints carregats**.

**Des d'una altra app del mòbil**: en un fitxer GPX, WPT o KML (descàrregues, WhatsApp, correu…), toca **Obrir amb…** o **Compartir** i tria **Fita**: si és un track, s'obre com a ruta; si només té waypoints, es carreguen a l'editor per connectar-los.
## Carregar un GPX (per exemple de Wikiloc)
paraules: gpx, importar, carregar, track, fitxer, arxiu, wikiloc, kml, descarregar ruta, cargar, importar gpx, load, import, file
porta: gpx
1. A **Rutes**, toca **+ Nova ruta** → **Carregar un GPX** (o **⋯ → Carregar un GPX** a l'editor).
2. Tria el fitxer GPX del mòbil o de l'ordinador.
3. Surt un menú per triar què vols que faci l'app: importar els punts que porta el GPX, calcular punts de pas automàtics, calcular plans B i calcular el desnivell amb el model del terreny.
4. Toca **Crear** i la ruta queda desada a **Rutes**.
A l'editor, **⋯ → Carregar un GPX** afegeix el track a la ruta que estàs editant (en un dia buit o com a dia nou).

## Buscar rutes fetes per altres (Wikiloc)
paraules: wikiloc, buscar rutes, rutes semblants, idees, altres rutes, trobar rutas, buscar rutas, find routes, other routes
porta: vista:vedit
A l'editor, **⋯ → Buscar rutes a Wikiloc** obre Wikiloc a la zona que veus al mapa (abans et confirma quina zona és). També cada resultat del cercador de l'editor té **🔎 Rutes aquí**.
Quan trobis una ruta, descarrega'n el GPX i torna a Fita amb **+ Nova ruta → Carregar un GPX**.

## Obrir, canviar o esborrar les meves rutes
paraules: rutes, les meves rutes, obrir, canviar de ruta, llista, esborrar, eliminar, borrar, abrir, mis rutas, my routes, delete, open
porta: vista:vlib
A **📚 Rutes** (a baix) hi ha totes les teves rutes.
- Toca una ruta per obrir-la i fer-la activa.
- Per esborrar-ne una, toca la paperera i confirma. Et quedes a la llista per continuar.
- Amb la ✕ del mapa principal tanques la ruta activa i el mapa queda sense cap ruta carregada.

## Editar una ruta
paraules: editar, modificar, canviar, corregir, arreglar, moure punts, editar ruta, edit, modify
porta: vista:vedit
Amb la ruta oberta, toca **⋯** a la targeta de baix → **Editar la ruta**. A l'ordinador, toca la targeta de dalt.
A baix hi ha una targeta amb els km, el desnivell i el temps del que edites, els plans i quatre eines. A sota sempre hi diu què has de tocar. Quan toques el mapa, la targeta es plega en una franja petita perquè vegis el mapa; toca-la, o la fletxa, per tornar a treure les eines:
- **Dibuixar**: allarga la ruta **pel final** o **pel principi**. **Pels camins** segueix els camins sola; **A mà** fa línies rectes.
- **Refer**: canvia un tros. Toca on comença, on acaba i, punt per punt, per on ha de passar; quan acabis, **Fet**.
- **Esborrar**: un punt, un tros o tota la ruta.
- **Punt de pas**: toca la ruta on el vols i posa-li nom. Els **plans B i A+** també en poden tenir: tria el pla a la targeta, toca **Punt de pas** i toca el camí. Surten al mapa (2D i 3D), a la pestanya **Plans B** amb km, desnivell i hora, com a punt següent quan segueixes el pla, al GPX i a la fitxa del guia.
- **Perill**: toca el lloc exacte (sobre el pla A, un pla B o fora del camí), tria tipus i gravetat i descriu-lo en una frase. Surt al mapa principal, navegant, al briefing i a la fitxa del guia. Per canviar-lo, moure'l o esborrar-lo, toca'l amb la mateixa eina.
- **A, B1, B2…**: tria quin pla edites; **+** n'afegeix un (pla B o A+). En un pla B, **Nom i tipus** en canvia les dades.
- **⋯** (o estira la targeta amunt) obre la resta: nom, data i hores, dies i nits, punts de pas, color, invertir el sentit, GPX, waypoints i rutes semblants. A **Camí que busca** tries el **més curt** (per defecte: el més ràpid, preferint els senders senyalitzats GR, PR i SL, que són els que fa tothom) o el **més suau** (evita els pendents forts encara que sigui més llarg).
- **↶** desfà l'últim canvi i **Desar** ho guarda i ho torna a calcular tot. Si surts amb **←** sense desar, et pregunta si vols desar o descartar els canvis.

## Dividir una ruta en diversos dies
paraules: dies, dividir, partir, etapes, travessa, dos dies, varios dias, dividir en días, stages, split, multi day
porta: vista:vedit
1. A l'editor, toca **⋯ → Dies i nits**: hi ha una targeta per dia (km, desnivell i hores).
2. **Proposar**: tria quants dies i Fita reparteix la ruta amb hores semblants; si hi ha un refugi a prop del final d'un dia, hi posa la nit.
   Si una etapa fa més de 60 km, en desar Fita et pregunta si la vols repartir en dies. Si en fa més de 200, també pots desar **Només el recorregut** (ràpid, sense punts de pas ni plans B, amb alçades aproximades): quan després la reparteixis en dies i desis, Fita hi posa els punts i els plans B. No hi ha límit de llargada.
3. O bé **Afegir una nit** i toca el lloc del recorregut on dormiu: s'hi posa una tenda.
4. **Arrossega una tenda** pel recorregut per moure-la (mentre l'arrossegues veus els km i les hores de cada dia). **Toca-la** per posar-hi el nom (refugi, càmping…) o treure-la.
5. Toca una targeta per editar aquell dia i desa. Funciona igual amb una ruta nova que amb una de feta.
   Per escurçar una travessa, toca el dia i **Treure el dia**: s'esborra aquell dia amb el seu recorregut. Per unir dies, **Ajuntar amb el dia…** (o **Tot en un dia**); treure una tenda fa el mateix.
6. Al mapa, toca la línia d'un altre dia per triar-lo. Fora de l'editor, sota la targeta de la ruta surten els botons dels dies (Dia 1, Dia 2…). Al mapa es veuen tots els dies (els altres, de punts) i les tendes. A **Horari**, el **Resum de la travessa** dona per a cada dia la sortida, l'arribada prevista, els km i on dormiu, amb un avís si arribeu tard o de nit; toca'n un per planificar aquell dia (cada dia té la seva sortida i hora objectiu). El dia que toca segons la data es tria sol.

## Colors de les línies
paraules: colors, color, paleta, canviar color, pla A, pla B, A+, colores, colour, color palette, couleur, colore
porta: vista:vedit
A l'editor, **⋯ → Color** obre un menú amb el color del pla que estàs editant: el **pla A** (en una travessa, el del dia), els **plans B** o els **plans A+**. Toca un color o **＋** per triar-ne qualsevol altre; **Color de sempre** el torna com era.
Els colors valen per a totes les rutes: el mapa, l'editor, la navegació i el mapa de les fitxes.

## Invertir el sentit de la ruta
paraules: invertir, al revés, sentit contrari, girar, del revés, invertir sentido, reverse
porta: vista:vedit
A l'editor, amb el **pla A** triat, toca **⋯ → Invertir el sentit**. Després desa perquè es tornin a calcular els temps i els desnivells.
Si només vols fer-la al revés avui, no cal canviar-la: mentre navegues, toca ⏹ → **Fer-la en sentit contrari**.

## Punts de pas
paraules: punts de pas, waypoints, punts, fonts, colls, cims, noms dels punts, afegir punt, puntos de paso, waypoint
porta: vista:vedit
Els punts de pas (P1, P2…) marquen llocs importants: colls, fonts, cruïlles, refugis. L'app en pot calcular d'automàtics en desar: cims, colls, fonts, «Abans de la pujada» (per beure, treure capa i agrupar), punts de descans i les **cruïlles complexes**, on és fàcil equivocar-se de camí i cal reagrupar el grup.
- Per afegir-ne un a mà: a l'editor, **Punt de pas** i toca la ruta.
- Per canviar-ne el nom, la icona o el codi, o treure'l: **⋯ → Punts de pas** a l'editor.
- El que explicaràs pel camí es prepara a **Més → Briefing i explicacions**.

A l'editor, a **Punts de pas**, també pots canviar el **codi** del punt (P1, P4c…): és el que surt al mapa, a l'horari i a les fitxes; les notes del punt el segueixen. El codi i el nom també es poden canviar tocant la icona del punt. Si el codi nou ja és d'un punt de més endavant, aquell i els següents **corren un número**. **Numerar en ordre** els torna a posar P1, P2, P3… de dalt a baix.
## Distància, temps i desnivell
paraules: distància, temps, hores, durada, desnivell, pujada, baixada, quilòmetres, km, quant falta, fet fins ara, perfil, distancia, tiempo, desnivel, time, elevation, distance, profile
porta: pestanya:final
Al panell de sota del mapa principal, la pestanya **📏 Resum** et diu els quilòmetres, les hores i el desnivell de la ruta: el total, el que ja heu fet i el que us falta fins al final (o fins al punt que triïs). Mentre camineu s'actualitza sol amb el GPS.
Estira el panell cap amunt per veure-ho sencer.
**Perfil al mapa** (també en navegació): toca el perfil petit de la targeta de la ruta, o **Mapes i capes → Perfil**: mostra o amaga el perfil altimètric a sota del mapa, semitransparent. Es pot pintar per **Obaga / solell**, **% de pendent** o **Un sol color**. Passant el ratolí o el dit pel perfil veus al mapa on és aquell punt, amb l'alçada, els km i el pendent; tocant-lo, el mapa s'hi centra.

**Tocar un pla al mapa**: toca la línia del pla A o d'un pla B (o A+) i surt el seu resum: km, desnivell, temps en marxa, d'on surt i on torna, i quant guanyes o perds respecte al pla A. El pla tocat queda ressaltat i la resta, més apagada. Torna-hi a tocar (o ✕) per treure-ho. On dos plans comparteixen camí (p. ex. un pla B que torna pel mateix camí del pla A), el primer toc tria el pla A, el segon el pla B i el següent ho treu.

**Plans B en navegació (com al TwoNav)**: uns 150 m abans de la cruïlla d'un pla B, Fita et pregunta si vols fer-lo. **Sí** → passa a seguir el pla B (el mapa el ressalta i els km, el temps i l'arribada es compten pel pla B). **No** → el pla B queda descartat per a aquesta sortida. Amb el botó **🔀 Pla A ▾** de la navegació pots canviar de pla quan vulguis. A **Configuració** pots desactivar la pregunta o canviar la distància (100, 150 o 300 m).

## Planificació: horaris de pas i hora límit
paraules: planificació, planificar, horari, horaris, hora de pas, hora límit, hora de tornada, girar cua, ritme, trams, a quina hora, arribarem, planificación, horario, hora límite, ritmo, planning, schedule, turn back time, pace
porta: pestanya:trams
La pestanya **🕒 Horari**, al panell de sota del mapa principal, és l'horari de la sortida: per a cada tram i punt de pas, a quina hora hi arribareu segons el vostre ritme i l'hora de sortida, i l'**hora límit** de cada punt: l'última hora a què hi podeu passar per arribar al final a l'hora que voleu.

**Toca un punt** de la taula de trams i el mapa (2D o 3D) hi va: queda marcat en taronja al mapa, al perfil i a la taula.
- El dia de la sortida, compara l'hora real amb la prevista i saps al moment si aneu bé de temps.
- L'hora de sortida, el ritme i les parades es canvien a l'editor, a **Nom, data i hores**.
- El resum de dalt del panell et diu a quina hora arribareu i, si aneu tard, quin pla B us convé i fins a quina hora ho podeu decidir. Si la ruta no cap en un dia, també t'ho diu. Toca'l per obrir la planificació.
- **🥾 Camins i dificultat** (a sota de l'horari): el grau de dificultat SAC de la ruta (de T1 a T6, i les vies ferrades), amb una marca a cada tram T3 o més difícil, i els senders senyalitzats per on passeu (GR, PR…), en ordre. T'avisa dels trams per corriols sense senyalitzar. Les dades són d'OpenStreetMap. Si marques **Temps segons la dificultat del camí**, els trams difícils compten més temps a l'horari (T3 +20 %, T4 +35 %, T5 +55 %, T6 +75 %, via ferrata +50 %, només en la part difícil); amb «faig tota la ruta i arribo a l'hora» l'arribada no canvia i s'ajusta el ritme que cal portar.

## La pantalla de la ruta
paraules: ruta oberta, targeta, panell, tancar la ruta, on és, menú, botons, pantalla, perfil petit, plans, ruta abierta, tarjeta, panel, open route, card, itinéraire ouvert, percorso aperto
porta: pestanya:final
Amb una ruta oberta, el mapa ocupa tota la pantalla. A baix hi ha la targeta de la ruta: nom, km, desnivell, hores, perfil i els plans.
- Toca **A**, **B1**, **B2**… o la línia al mapa per veure cada pla. Torna-hi a tocar per deixar-lo de ressaltar.
- **Estira la targeta amunt** (o toca'n la nansa o el nom). Un segon toc, o tocar la pestanya que ja és oberta, l'obre del tot; un tercer, o tocar el mapa, la tanca. Hi trobes: Resum, Horari, Plans B, Meteo, Neu, Seguretat i Fitxes.
- **⋯**: editar, compartir, briefing, invertir el sentit, canviar de ruta i tots els menús.
- A dalt: **✕** tanca la ruta (queda desada a Rutes), la **lupa** cerca un lloc i **SOS** obre les emergències.
- A la dreta: on ets o tota la ruta, mapes i capes, i 3D.
- **Baixa la targeta** (o toca el mapa) per veure més mapa: en queda el nom. Toca'l, estira'l amunt o torna a tocar el mapa perquè torni a sortir amb el perfil. A l'ordinador, si tanques el perfil, el botó **Perfil** de sota del mapa el torna a obrir.

## Mapes i capes
paraules: mapa, mapes, capes, topogràfic, satèl·lit, foto aèria, icgc, ign, opentopomap, canviar mapa, mapas, capas, satélite, layers, satellite, base map
porta: capes
Amb **dos dits** pots girar el mapa, inclinar-lo (arrossega'ls amunt o avall alhora) i fer zoom, també en 2D; a l'ordinador, arrossega amb el botó dret. L'agulla vermella i grisa torna el nord a dalt.

Toca el botó de les capes (a la dreta del mapa). Hi ha:
- **El mapa**: una mostra de cada mapa de la zona on ets (ICGC a Catalunya, IGN, ortofoto…) i dels de tot el món. Toca'n un per canviar-lo. Per defecte és el mateix a tot el món (Mapa Fita: relleu, corbes de nivell, boscos, rius i cims), i el que triïs es manté fins que el canviïs. De molt lluny es veu un mapa del món amb països i mars, i en acostar-te surt el de detall.
- **Capes**: **pendents de més de 30°** (toca 30–35°, 35–40°, 40–45° o > 45° per triar quines es pinten), camins i senders, mapa de calor de Strava i cobertura del 112 (a Catalunya). La capa de pendents surt del model del terreny: orienta, però no substitueix el butlletí d'allaus.
- **Zones d'allaus** (Catalunya): on n'han baixat o n'hi poden baixar, segons el mapa de l'ICGC. No és el perill d'avui: el butlletí és a **Meteo**.
- **La ruta**: **color segons la inclinació** (verd, menys del 10 %; groc, 10–20 %; taronja, 20–30 %; vermell, més del 30 %), plans B i A+, fletxes de sentit i passos delicats. Navegant, també els noms i la meteo dels punts.
- **Perfil**, **Brúixola** i **Descarregar mapes** per anar sense cobertura.
- **Opacitat**: dues barres, una per aclarir el **mapa** i l'altra per aclarir el **pla A**. Els mapes d'altres països surten sols, amb les mostres de dalt, quan el mapa és en aquell país.

## Els teus mapes
paraules: importar mapa, mapa propi, mbtiles, pmtiles, osm, openstreetmap, sense cobertura, offline, alpina, cdem, importar mapas, import map, own map, importer carte, importare mappa
porta: capes
A **Mapes i capes**, toca **Els teus mapes** (el requadre amb el +) i **Triar un fitxer**. Fita obre mapes en **MBTiles** i **PMTiles**, tant d'imatges com d'**OpenStreetMap**.
- El mapa es desa en aquest aparell: funciona **sense cobertura**, també a l'editor i en 3D. No entra a la còpia de seguretat.
- Surt a **Mapes i capes** amb els altres. Fora de la zona del teu mapa, Fita posa el mapa de sempre.
- Per canviar-li el nom, toca'l a la llista. Per treure'l, toca dos cops la paperera.
- **D'on treure'n un d'OpenStreetMap**: a BBBike tries la zona; a Geofabrik hi ha regions i països sencers.
- Els mapes d'OpenStreetMap no solen portar **corbes de nivell**.
- No es poden obrir els mapes de TwoNav (.rmap), el seu relleu (.cdem) ni els de Garmin (.img): són formats propis d'aquelles marques.

## Mapa en 3D
paraules: 3d, 3D, relleu, vista 3d, mapa 3d, inclinar, girar el mapa, relieve, terrain, tilt, relief, rilievo
porta: 3d
Toca **3D** (a la dreta del mapa, sota de Mapes): s'obre a la mateixa zona que miraves, amb ruta o sense (p. ex. cerca «Aneto» i toca 3D). El mapa que tens triat s'estén sobre el relleu, amb la ruta de tots els dies, els plans B, els punts i on ets (GPS).
- Hi funciona **el mateix que al 2D**: cerca, canviar de mapa i de capes, camins i senders, i tocar una línia per triar el **pla A, B o A+**.
- **Navegar en 3D**: entra a Navegar amb el 3D obert (o toca 3D mentre navegues). El mapa et segueix i gira cap on camines, amb els mateixos avisos de cruïlla i de desviament. Si una paret et tapa, es mira més des de dalt.
- **Amb ordinador**: el comandament rodó de baix a la dreta gira (◀ ▶) i inclina (▲ ▼) el mapa; mantén premut per fer-ho seguit. L'agulla del mig torna el nord a dalt. També pots arrossegar amb el botó dret del ratolí.
- Amb **dos dits**: arrossega amunt o avall per inclinar-lo i gira'ls per girar-lo. La fletxa vermella i grisa (surt quan el mapa està girat) torna el nord a dalt; navegant, un segon toc fa que torni a girar amb tu.
- **Noms**: els dels punts de la ruta es llegeixen encara que quedin darrere d'una muntanya (el punt surt més apagat). Els de cims, colls, refugis i pobles surten drets sobre el relleu; es treuen a **Mapes i capes → Noms en 3D**.
- **2D** torna al mapa normal, al mateix lloc.
- Sense cobertura funciona si has descarregat els mapes de la ruta (**Mapes i capes → Descarregar mapes**): inclou el relleu. Les rutes descarregades abans de la 1.28 s'han de tornar a descarregar.
- El 3D gasta més bateria que el 2D.

## Mostrar camins i senders
paraules: camins, senders, gr, pr, sl, corriols, pistes, mostrar camins, marques, osm, caminos, senderos, trails, paths
porta: marca:m-cam
A **Mapes i capes** (botó de les capes, a la dreta del mapa), **Camins i senders** mostra o amaga els camins d'OpenStreetMap i els senders homologats GR, PR i SL.
- Els camins surten sols: de lluny es veuen les carreteres principals i, a mesura que t'apropes, les petites, les pistes i els corriols. Els senders senyalitzats es veuen de més a prop (uns 5 km d'amplada).
- **Com es distingeixen**: la pista és una línia color sorra amb vora marró (més clara si és asfaltada); el corriol, una línia discontínua fosca; les escales, a punts, i les voreres i carrils bici dels pobles, en gris fi.
- **Noms dels senders**: a sobre de cada sender hi surt el codi (GR 11, PR-C 13) o, si no en té, el nom, tal com surt als rètols. Les **grans rutes** d'altres països que no són GR (com la Via Lícia, «Likya Yolu», a Turquia) van en color porpra i es veuen de lluny; els itineraris locals, en gris.
- Les zones que mires queden desades per veure-les sense cobertura.

## Navegar una ruta
paraules: navegar, seguir la ruta, gps, on sóc, guiar, avisos, desviar, perdut, navegación, seguir, navigate, follow, where am i
porta: nav
1. Toca **Navegar** (a baix, a la targeta de la ruta).
2. El mapa es posa a pantalla completa, inclinat i girat amb la marxa, com un navegador de cotxe, i et segueix. L'**agulla vermella i grisa** el posa pla amb el nord a dalt; un altre toc torna a la vista de marxa. És el mapa 2D: no hi ha relleu i carrega menys el mòbil que el 3D.
3. Si mous el mapa amb el dit, deixa de seguir-te; toca el botó verd de dalt a la dreta (**On sóc**) per tornar-hi. A la mateixa columna, la **brúixola**. Al cap de 10 segons hi torna sol; es pot treure a **Configuració → Control**.
4. A **Mapes i capes** pots mostrar o amagar els **noms dels punts** i la **meteo dels punts que queden**.
5. **SOS** obre les emergències; amb la fletxa enrere tornes a navegar.
6. **Pausa** (a baix a la dreta) apaga el GPS i els avisos per estalviar bateria mentre pareu; **Reprendre** ho torna a engegar. En pausa, l'app no et pot avisar si surts de la ruta: a l'Android t'ho recorda al cap de mitja hora i d'una hora.
7. Si camines **en sentit contrari** (per exemple, si comences una ruta circular pel final), al cap d'uns 100 m t'avisa que ets **fora de ruta**, encara que el camí sigui el mateix, i no compta res fins que tornis a anar bé. Si la vols fer al revés, toca **Sí, guia'm al revés** i tot es recalcula al revés: punt següent, quilòmetres, hores i plans B. També ho pots fer a mà amb el botó ⏹ → **Fer-la en sentit contrari**. La ruta desada no canvia: en reiniciar-la, o l'endemà, torna a estar com la vas planificar.
**Acabar la ruta** (botó ⏹) atura el temps i deixa el resum tal com ha quedat; si la tornes a iniciar, comença de zero.
No es compta res fins que toques **Iniciar** i ets a la ruta: abans, el panell et diu on és l'inici i el resum de la ruta sencera. En iniciar, el mapa s'acosta (nivell 19; amb **+** encara es pot acostar una mica més). Si t'hi afegeixes a mig camí, el tros d'abans no compta com a fet.
L'app t'avisa si et desvies de la ruta (a partir d'uns **30 m**; ho pots canviar a 45 o 60 m als avisos, a **Configuració**) o si arribes a un punt de pas. A l'Android segueix funcionant amb la pantalla apagada.

## Zoom durant la navegació
paraules: zoom, apropar, allunyar, escala, navegació, zoom navegación, zoom level, tornar sol, recentrar, mapa es mou sol, centrar
porta: conf:control
A **Configuració → Control** pots triar el zoom del mapa quan navegues (de 14 a 20; per defecte 19). Si vas ràpid (bici, cotxe), el mapa s'allunya sol. Cada ruta comença amb aquest zoom; el que canviïs caminant val per a aquella ruta. Hi ha també **Tornar sol on sóc després de moure el mapa**: **Només navegant** (per defecte), **Sempre** o **Mai**. Quan hi torna, ho fa al cap de 10 segons.

## GPS i ubicació
paraules: gps, ubicació, localització, posició, permís, no em troba, ubicación, location, permission
porta: mes
El GPS s'encén i s'apaga a **Més → GPS**.
- Si no et troba, comprova que l'app té permís d'ubicació (al mòbil, a Ajustos de l'app; a l'ordinador, a la icona del cadenat del navegador).
- A l'ordinador la posició és aproximada (no té GPS): per navegar al camp, fes servir el mòbil.
- **Més → Provar els avisos** et deixa comprovar que els avisos sonen.

## Meteo
paraules: meteo, temps, previsió, pluja, vent, temperatura, tempesta, radar, avisos meteorològics, tiempo, lluvia, weather, forecast, rain, wind
porta: vista:vmet
A **⛅ Meteo** (a baix) tens:
- **Meteo al vostre pas**: la previsió a cada punt a l'hora que hi passareu.
- **Meteo de la zona** i **avisos** oficials (AEMET) i radar.
Cal que la ruta tingui data i hora de sortida.
- A **Meteo al vostre pas**, la columna **0 °C · neu**: l'alçada de la isozero (en taronja si és per sota del punt: hi glaça) i el gruix de neu previst a cada punt.

## Neu i allaus
paraules: neu, allaus, allau, hivern, butlletí, perill d'allaus, avaluator, raquetes, esquí, nieve, aludes, avalancha, snow, avalanche
porta: sec:vmet:hivern-card
A **⛅ Meteo** (a baix) hi ha la secció **❄️ Neu i allaus**:
- El **butlletí oficial** de la zona (EAWS) en un mapa interactiu, o una estimació a partir de la meteo on no n'hi ha.
- Si no hi ha **butlletí per al dia de la sortida**, es mostra el més proper (fins a 10 dies) amb un avís que diu de quin dia és; al mapa es compta el més desfavorable entre aquest butlletí i l'estimació amb la meteo. La fitxa del guia també ho avisa.
- Els **problemes d'allaus** del butlletí (principal i secundari), amb les orientacions i l'altitud on són, la **tendència** i el grau dels últims 7 dies.
- La **rosa d'orientacions i altituds** (petita dins del mapa, a baix a l'esquerra; toca-la per ampliar-la) de la ruta, les zones de sortida i les trajectòries possibles.
- L'**Avaluator**, amb les observacions de camp que marquis. Surt plegat amb el resultat; toca'l per obrir-lo o tancar-lo.
És una ajuda: no substitueix el teu criteri ni la informació oficial.
En una travessa, tria el dia amb els botons **Dia 1, Dia 2…**: el mapa d'allaus dibuixa la ruta d'aquell dia i la creua amb el butlletí.

## Seguretat i passos delicats
paraules: seguretat, perill, passos delicats, aeri, grimpada, cadenes, vies ferrades, dificultat, seguridad, peligro, safety, danger, exposed
porta: vista:vseg
A **Més → Seguretat** l'app busca sola els passos delicats: segons el mapa (passos equipats, vies ferrades, camins mal marcats, guals…) i segons el relleu (pendents molt forts o trams aeris). Els veus **numerats al mapa**, en 2D o 3D, i a sota **un cada vegada**: llisca o toca un número.

- **Posar al mapa**: l'acceptes. Surt al mapa principal, a la navegació, al briefing i a la **fitxa del guia**. El número passa de buit a ple.
- **Descartar**: no hi és o no cal. Es pot recuperar a **Tots els perills → Descartats**.
- El **número** és l'ordre en què els trobes fent la ruta. Si n'hi ha uns quants d'iguals (p. ex. tres guals), els pots acceptar o descartar tots de cop.
- **Nota**: com és el pas, material, on assegurar… Va a la fitxa del guia.
- El número al costat de **Seguretat** diu quants en queden per revisar. Fins que no els acceptis, no surten enlloc més.

Els teus s'afegeixen a l'**editor**, amb l'eina **Perill**. Que l'app no trobi res no vol dir que no hi hagi dificultats.

Al mapa són els **triangles** (de lluny, punts): **toca'n un** i surt allà mateix quin perill és, amb quina gravetat i on. **Veure'n més** l'obre a Seguretat.

## Briefing i explicacions
paraules: briefing, explicacions, explicar, guió, punts d'interès, llocs d'interès, geologia, fauna, flora, patrimoni, paisatge, història, buscar informació, explicaciones, patrimonio, talking points, heritage, wildlife, inaturalist, foto, fotos, photo, bolets, setas, mushrooms, traduir, traducció, idioma, translate, translation, treure, deseleccionar
porta: vista:vguio
A **Més → Briefing i explicacions** prepares **què explicaràs i on**. Surt el mapa de la ruta amb les explicacions numerades, en 2D o 3D, i a sota una cada vegada: llisca o toca un número.

- **Afegir-ne una**: toca el lloc al mapa. Tria el tema (geologia, fauna, flora, patrimoni, paisatge o altres), posa-hi un títol i el que explicaràs i, si vols, una pregunta per al grup. Torna a tocar el mapa per moure el punt. **Proposa'm un text** t'omple el que diuen les fonts d'aquell lloc.
- **Buscar llocs d'interès**: tria els temes i l'app busca al llarg del camí, a qualsevol lloc del món. Les propostes surten amb el número buit: **Afegir**, **Editar** o **Descartar**. Només les que afegeixes van a la ruta. **Treure de la ruta** no l'esborra: torna a la llista i la pots tornar a posar. A **Totes** ho fas amb un toc al cercle de cada una. Si tornes a buscar, les que havies descartat o esborrat d'aquells temes tornen a sortir.
- **D'on surt**: l'article sencer de la Viquipèdia (el teu idioma, el del país i anglès), triant-ne què és, la **història** i **com és**; Wikidata (època, estil, arquitecte, protecció), OpenStreetMap, mapes geològics de Macrostrat i espècies vistes a **iNaturalist** i GBIF. A l'estat espanyol, també els llocs d'interès geològic de l'IGME, i a la província de Barcelona, els Mapes de Patrimoni Cultural de la Diputació. Es busca per les coordenades del camí, no pel nom dels punts. Cada text porta la font: contrasta'l abans d'explicar-lo.
- **Fotos**: els llocs i les espècies porten una foto d'exemple per reconèixer-los, amb l'autor i la llicència. Toca-la per veure-la gran. Les de les explicacions que afegeixes es desen al mòbil i es veuen **sense cobertura**. No totes en tenen: només es fan servir les de llicència oberta.
- **Flora i fauna al mapa**: les espècies que algú ha vist **a tocar del camí** (a menys de 300 m) surten al mapa, allà on les van veure, amb l'explicació i una foto de llicència oberta. Són observacions verificades d'iNaturalist. Un animal es mou: hi pot ser o no. De les espècies amenaçades no es diu mai on són.
- **En el teu idioma**: si la font és en un altre idioma, el text es tradueix sol a l'idioma de l'app, sense clau ni compte. A sota hi diu que és una traducció automàtica i hi ha **Veure l'original**. Si canvies l'idioma de l'app, es tornen a traduir. El que has escrit tu no es toca. Hi ha un màxim de traduccions gratuïtes al dia; si s'acaba, veuràs l'original fins l'endemà, o ho pots traduir amb la teva clau de Claude.
- **A qualsevol lloc del món**: la Viquipèdia, Wikidata, OpenStreetMap, Macrostrat, iNaturalist i GBIF funcionen pertot, també en l'idioma del país. També busca els **cims, llacs i glaceres coneguts dels voltants**, fins a 10 km, amb la distància al camí. Les fonts locals (IGME, Diputació) s'hi afegeixen on n'hi ha.
- **Veure el mapa sencer**: toca o arrossega avall la ratlleta de dalt del panell i es plega. Queda el nom i les fletxes; toca'l per tornar-lo a obrir. A **Seguretat** funciona igual.
- **La resta d'espècies** de la zona i de l'altitud de la ruta surten a la llista sense lloc fix; si vols, **Posar-la al mapa**. També et marca on el camí passa **del solell a l'obaga**. A l'hivern hi ha menys flors i insectes.
- **Totes de cop**: a la llista, **Afegir-les totes** posa a la ruta les espècies proposades.
- **Bolets**: es diu com són i on viuen, però no si es poden menjar. Amb una foto no n'hi ha prou per identificar-los.
- Amb la clau de Claude (Configuració), **Buscar també al web** troba més llocs i **Redactar el text** l'escriu per dir-lo en veu alta, sempre amb la font. Gasta saldo de la teva clau.

El que afegeixes surt al **mapa principal** (toca la icona i es llegeix allà mateix), a **Explicar** mentre navegues i a la **fitxa del guia**, amb mapa i llista. Es pot amagar a **Mapes i capes → Explicacions**. Les notes que tenies als punts de pas també hi són.

La pestanya **Briefing** és el guió d'abans de començar a caminar: presentació, on som, detalls de la ruta, material i normes del grup.

## Emergències i 112
paraules: 112, emergència, sos, socors, accident, rescat, telèfon, coordenades, emergencia, rescate, emergency, rescue
porta: vista:v112
El botó vermell **SOS** (a dalt a la dreta) obre **Emergències 112**: on ets (coordenades per dictar), cobertura del 112 a la ruta, protocol PAS, telèfons i serveis a prop.

## Fitxes per als clients
paraules: fitxa, fitxes, client, clients, pdf, imprimir, fitxa tècnica, briefing, compartir amb clients, ficha, cliente, imprimir, sheet, client, print
porta: vista:vfit
A **Més → Fitxes** prepares la **fitxa del client** i la **fitxa tècnica del guia** de la ruta activa: material, menjar i aigua, meteo, pla alternatiu, preu i condicions, telèfons… Es poden imprimir, desar en PDF o publicar amb un enllaç per enviar als clients.
El nom, el telèfon, l'empresa i la titulació del guia es posen un sol cop a **Configuració → El meu perfil** i surten sols a totes les fitxes. A la fitxa, a «Guia i empresa», només cal canviar-ho si una sortida és diferent.
La **fitxa tècnica del guia** surt en PDF A4 de diverses pàgines, com una fitxa feta a mà: portada amb logística, material i seguretat; per a cada dia, el pla A amb hores límit i una columna per a l'hora real, el perfil, el mapa dels plans B amb els punts clau en UTM i les fitxes de cada pla B; els plans A+; el pla C; la previsió del dia (com a la pestanya Meteo), l'hora a hora, la meteo sobre la ruta, els avisos meteorològics de la zona, el mapa de fronts i els llindars de decisió; la cobertura del 112; el butlletí d'allaus amb el perill principal i el secundari ben destacats (sempre que n'hi hagi a la zona), i els annexos de reconeixement i passos delicats. Els tracks GPX van adjunts dins del PDF. Al final del formulari hi ha camps per a la pernocta, els vehicles, quan s'activen els B, els llindars i el reconeixement.

## Compartir una ruta (WhatsApp o GPX)
paraules: compartir, enviar, exportar, gpx, descarregar, passar la ruta, whatsapp, compartir ruta, exportar, share, export, send, fitxer de fita, json, passar al mòbil, passar a l'ordinador, un altre mòbil
porta: marca:m-comp
Amb la ruta oberta, toca **⋯** a la targeta de baix → **Compartir** (a l'ordinador, la targeta de dalt), i tria:
- **Missatge per als clients (WhatsApp)**: un missatge amb el dia, l'hora de trobada i de començar a caminar, el punt de trobada, l'avís d'arribar d'hora perquè l'aparcament s'omple, una meteo senzilla, el calçat i la roba, l'aigua, el menjar i els enllaços de la fitxa i del track (si ja els has pujat des de **Fitxes**).
- **Track GPX**: tria què comparteixes. **Pla A** (per al rellotge GPS: Garmin, COROS, Suunto, Polar…), amb les cruïlles dels plans B com a punts de pas; **un pla B o A+** sol; o **tots els plans junts**, un track per pla, per a Land, Wikiloc o OsmAnd. Els rellotges i COROS ajunten tots els tracks d'un fitxer en un de sol (i hi dibuixen línies rectes entre l'un i l'altre): per seguir-lo, comparteix un sol pla.
- **Ruta sencera, per obrir-la amb Fita**: un fitxer `.fita.json` per passar la ruta del mòbil a l'ordinador o a l'inrevés, sense compte ni núvol. Hi va tot: horaris, parades, plans B, passos delicats, explicacions, notes i fitxa.

**Obrir-la a l'altre aparell**: envia't el fitxer (WhatsApp, Drive, correu…). A l'Android, toca'l i tria **Fita**. A l'iPhone i a la web, **Rutes → + Nova ruta → Obrir un fitxer de Fita**. Al programa de Windows, **Fitxer → Obre una ruta o un GPX…** o arrossega'l a la finestra; el fitxer que crea **Fitxer → Desar** també s'obre al mòbil. Si ja tens aquella ruta, Fita et pregunta si la vols substituir.

## Funcionar sense cobertura
paraules: sense cobertura, offline, sense internet, sense connexió, descarregar mapes, desar mapes, sin cobertura, sin conexión, offline maps
porta: conf:mem-sec
Les rutes queden desades al mòbil. Els mapes i camins que has mirat també es guarden, i a **Configuració → Memòria del mòbil** pots veure què ocupa cada cosa. Abans de sortir, mira la ruta sencera als mapes que faràs servir perquè quedin desats.

## Guardar les rutes al núvol
paraules: github, núvol, sincronitzar, còpia, backup, pujar rutes, token, compartir amb el company, repositori, nube, sincronizar, sync, cloud, correu, codi, pla de pagament, gratuït, email, code, plan
porta: conf:g-sec
A **Configuració → ☁️ Núvol** entres amb el teu correu: t'arriba un codi de 6 xifres i ja hi ets, sense contrasenyes. Després, a **Les meves rutes**, el botó **☁️ Penjar al núvol** desa la ruta i la tens a qualsevol mòbil o ordinador on entris amb el mateix correu.
- **Pla gratuït**: fins a 2 rutes al núvol.
- **Pla de pagament**: rutes il·limitades i els tracks (GPX) penjats al núvol, enllaçats a les fitxes per als clients. S'activa amb un codi a **Configuració → ☁️ Núvol → Passar al pla de pagament**.
- **Sortir del núvol** tanca la sessió en aquell aparell; les rutes es queden al mòbil i al núvol.
L'equip de Fita pot fer servir GitHub a **Avançat · GitHub** (token només dins de l'app; no el passis per xat ni per correu).

## Fita a l'ordinador (Windows)
paraules: ordinador, windows, pc, programa, escriptori, pantalla gran, portàtil, instal·lar al pc, ordenador, computer, desktop
porta: marca:ft-nav
A l'ordinador, Fita es veu diferent: una barra de botons a l'esquerra, el panell de la ruta sempre obert al costat i el mapa a la resta de la pantalla. Passa a la web quan la finestra és prou ample i també al programa **Fita per a Windows**, que s'instal·la des de *Releases* de GitHub amb el fitxer `Fita-…-Windows.exe` (Windows avisa el primer cop: «Més informació» → «Executa igualment»).
Al programa de Windows, el menú **Fitxer** té **Desar** (Ctrl+S: la ruta a la carpeta de les rutes i els seus GPX a la dels tracks), **Desar com a…** (tries on), **Obre una ruta o un GPX…** (Ctrl+O) i les opcions per triar les dues carpetes (per defecte, Documents\Fita\Rutes i Documents\Fita\Tracks). Pots arrossegar un GPX a la finestra per obrir-lo. Dreceres: **Ctrl+O** obrir un GPX, **Ctrl+F** cercar un lloc, **Ctrl+1** mapa, **Ctrl+2** rutes, **Ctrl+3** meteo, **Ctrl+4** fitxes, **Ctrl+5** configuració. A l'ordinador no hi ha el botó Navegar: la navegació és per al mòbil. També les pots canviar a **Configuració → Carpetes**. **Esc** surt de la pantalla completa.

**Amagar el panell**: la pestanya **◀** a la vora del panell de la ruta (o **Ctrl+B**, o Visualitza → Amagar o mostrar el panell) l'amaga i el mapa ocupa tota la pantalla; **▶** el torna a treure.
## Novetats
paraules: novetats, versió, canvis, què hi ha de nou, actualització, novedades, versión, what's new, changelog
porta:
- **1.41**: en desar una ruta al núvol o en un fitxer hi va també tot el que Fita ha trobat a **Seguretat** i a **Explicacions**, encara que no ho hagis triat: a l'altre aparell no cal tornar-ho a buscar.
- **1.41**: els senders sense codi ara porten el **nom** (Via Lícia, a Turquia: «Likya Yolu»), les **grans rutes** d'altres països tenen color propi i la capa de senders cobreix molts més països. El mapa és més fluid: en deixar-lo anar llisca sempre, tots els girs de la rodeta compten i, en allunyar-te, ja no queda en blanc.
- **1.41**: el mapa va molt més de pressa (es dibuixa a part i l'app no s'atura), les **pistes** i els **corriols** ja es distingeixen, i «Mapes i capes» torna a oferir els mapes del lloc que mires.
- **1.41**: **Mapa Fita**, el mapa de fons propi: igual a tot el món, net, amb relleu i corbes de nivell, i es pot desar per anar sense cobertura.
- **1.41**: **mapa** més net: el mateix a tot el món, i el canvies tu quan vols; allunyant-te arribes a veure el món sencer; els camins ja no tapen els noms; surten per ordre (autopistes, carreteres, GR i PR, pistes i corriols), i en deixar anar el mapa continua lliscant.
- **1.41**: rutes **molt llargues**, sense límit: Fita proposa repartir en dies les etapes de més de 60 km, les travesses gasten molta menys memòria i dades, i mentre es crea una ruta pots tocar **Cancel·lar**.
- **1.41**: **camins** nous: es veuen des de tota Europa fins al corriol, cada zoom amb el seu detall, apareixen suaument i sense trossos en blanc, i els senders GR, PR i SL són una línia contínua. També a l'editor i en 3D.
- **1.40**: **vas en sentit contrari?** Si comences una ruta circular pel final o fas mitja volta, Fita se n'adona, t'avisa i, si vols, et guia en aquell sentit. I botó de **pausa** en navegar: apaga el GPS per estalviar bateria. El **mapa 2D** ara també es gira i s'inclina amb **dos dits**, i en navegar es veu com un navegador de cotxe, amb més camí pel davant. I **no es compta res** fins que inicies la ruta i hi ets, i en acabar-la el temps s'atura. Avisa abans si surts del camí: a **30 m**. A les explicacions, la **fauna i la flora** són les de debò de la zona: en una ciutat ja no hi surten animals de la muntanya del costat.
- **1.39**: la **flora i la fauna, al mapa**: les espècies que algú ha vist a tocar del camí surten allà on són, amb l'explicació i la foto.
- **1.38**: les **explicacions** surten completes i amb fotos també a l'ordinador (abans, si una font deia que li fèiem massa preguntes seguides, en faltaven moltes); ara la cerca s'espera i, si alguna font no ho dona tot, t'ho diu. Repàs de tota l'app en castellà, anglès, francès i italià: també els menús de Windows, les notificacions del mòbil, els vents i les fitxes.
- **1.37**: totes les **explicacions en el teu idioma**: les que venen d'una font en un altre idioma es tradueixen soles, i pots veure l'original. **Posar i treure** una explicació de la ruta és un toc, i no s'esborra. La llista **Totes** es llisca des de qualsevol punt i es plega amb la ratlleta de dalt.
- **1.36**: **Explicacions** molt més completes: història i descripció de cada lloc, i com reconèixer cada planta i cada animal, amb **foto** (també sense cobertura); el panell es **plega** per veure el mapa sencer, i també surten els cims coneguts dels voltants. Més fonts: iNaturalist, Diputació de Barcelona i IGME. Torna a prémer **Buscar llocs d'interès** a les rutes que ja tenies.
- **1.35**: **passar rutes entre el mòbil i l'ordinador** amb un fitxer: **Compartir → Ruta sencera, per obrir-la amb Fita**. Al fitxer i al **núvol** ara hi van també l'hora de sortida, el ritme, les parades i els passos delicats revisats.
- **1.34**: **punts de pas**: el codi i el nom que hi poses a l'editor són els mateixos que es veuen al mapa i a tot arreu, i el **codi ja no desapareix** quan canvies el nom. Si poses un codi que ja hi és més endavant, els següents corren un número. Nou: **Numerar en ordre**.
- **1.33**: al mapa principal, si mous el mapa per mirar la ruta, **ja no torna sol on ets**. A **Configuració → Control** tries si vols que hi torni només navegant, sempre o mai.
- **1.32**: **Buscar llocs d'interès** una altra vegada ja no en troba menys: tornen a sortir les que havies descartat o esborrat, i es conserva el que ja s'havia trobat. **Idiomes**: els avisos dels plans B surten sencers en castellà, anglès, francès i italià, i els noms dels llocs ja no es tradueixen.
- **1.31**: **Flora** a «Buscar llocs d'interès»: ara troba arbres, arbustos i flors de la ruta a tot el món, també a l'alta muntanya. Els arbres i arbustos vistos a tocar del camí surten al mapa, i es marca on passes del solell a l'obaga.
- **1.30**: a l'**editor**, només el pla que edites porta color; els altres surten en gris i amb el seu nom; també pots posar **punts de pas als plans B i A+**, amb la seva hora. **Mapes i capes**, sense llistes repetides. Logo nou. Nou: **Els teus mapes**, per obrir mapes teus en MBTiles o PMTiles, també d'OpenStreetMap. Les dues barres d'**opacitat** són a la vista a **Mapes i capes**; «Més opcions» ja no hi és. Toca un **triangle de pas delicat** al mapa i t'explica el perill allà mateix. **3D a l'ordinador**: fletxes per girar i inclinar el mapa. Capa **Zones d'allaus** de l'ICGC al mapa principal, a l'editor i en 3D. **Seguretat amb mapa**: els perills que troba l'app surten numerats al mapa (2D i 3D) i els revises d'un en un; només els que acceptes van al mapa principal, al briefing i a la fitxa del guia. A l'**editor**, eina nova **Perill** per posar-hi els teus. **Fitxa del guia**: l'annex de passos delicats és ara un mapa amb els perills numerats i, a sota, la llista en el mateix ordre; els tracks es baixen amb un enllaç curt i ja no queda una pàgina quasi buida. **Visita guiada**: ensenya on són el Resum i l'Horari encara que el panell estigui amagat, i també Seguretat. La targeta de la ruta també es plega si l'abaixes a poc a poc. **Taula de trams**: toca un punt i el mapa hi va; queda marcat al mapa, al perfil i a la taula. **Briefing i explicacions**, pantalla nova: toca el mapa per posar el que explicaràs (geologia, fauna, flora, patrimoni, paisatge) i busca llocs d'interès al llarg de la ruta, a tot el món i en diverses fonts; el que afegeixes va al mapa, a la navegació i a la fitxa del guia.
- **1.29**: en **3D**, noms de cims, colls, refugis i pobles drets sobre el relleu, i els dels punts de la ruta sempre llegibles. Navegant, la meteo dels punts es veu més gran i, si el punt següent no surt a la pantalla, a sota hi ha els tres propers. **Allaus**: si no hi ha butlletí per al dia de la sortida, es mostra el més proper, ben avisat.
- **1.28**: **Editor nou**, amb la mateixa pantalla neta: una targeta amb les xifres, els plans i quatre eines (Dibuixar, Refer, Esborrar i Punt de pas), i la resta a **⋯**. **+** al mapa per dibuixar una ruta al lloc que mires. L'editor i el mapa compten igual el desnivell i el temps. **Pantalla neta**: amb la ruta oberta, una sola targeta a baix (perfil, plans i Navegar) que s'estira per veure horari, meteo, neu i fitxes, i només tres botons a la dreta. **Mapes i capes** nou, amb una mostra de cada mapa. **Pendents** per trams (30, 35, 40 i 45°) i **ruta pintada segons la inclinació**, també en 3D. **SOS** també navegant. Icones noves. La targeta es plega sola quan toques el mapa. Navegant, la **brúixola** a la dreta en lloc del botó «Seguir-me».
- **1.28**: **mapa en 3D**: toca **3D** a la dreta del mapa i el mateix mapa es posa sobre el relleu, amb ruta o sense. Hi pots cercar, canviar de capes, tocar els plans A, B i A+ i **navegar**: el mapa et segueix i gira amb tu. També sense cobertura, amb els mapes descarregats.
- **1.27**: al mapa d'allaus, en una travessa, pots triar el dia (Dia 1, Dia 2…) per veure si la ruta de cada dia passa per terreny d'allaus.
- **1.26**: **🥾 Camins i dificultat** a l'horari: grau SAC de cada tram, senders senyalitzats i avís dels corriols sense marcar (també a les fitxes); opció de temps segons la dificultat. A Meteo al vostre pas, la isozero i el gruix de neu a cada punt. A l'editor, si «el més suau» fa massa volta, s'agafa el camí més curt i t'ho diu.
- **1.25**: la roseta de la ruta del butlletí d'allaus surt petita dins del mapa (toca-la per ampliar-la). Els textos dels rellotges ja no parlen només de COROS: valen per a Garmin, COROS, Suunto, Polar…
- **1.24**: al menú **Més**, **Configuració** és al costat d'Activitats; on un pla B passa pel mateix camí que el pla A, toca dos cops per triar el pla B.
- **1.23**: el mapa ja no es talla als extrems (es pot donar la volta al món); sense cap ruta, el mapa s'obre veient tota la península; l'escala del mapa funciona també amb el zoom allunyat. Després de donar la volta al món, el mapa de cada zona es tria bé.
- **1.22**: el mapa ja no queda en blanc fora de la zona del mapa triat (p. ex. ICGC a l'Aneto): s'hi posa sol el mapa recomanat d'aquella zona; Catalunya, Andorra, Aragó i el Rosselló es distingeixen millor a les fronteres.
- **1.21**: dividir en dies és més fàcil: requadre **Dies** a l'editor amb una targeta per dia, **Proposar** (reparteix la ruta en els dies que diguis, amb hores semblants i buscant refugis) i **tendes** al mapa que pots arrossegar, posar-hi nom o treure. A **Horari**, **Resum de la travessa** amb l'horari de cada dia; els dies es trien sota la targeta de la ruta i el del dia es tria sol. Al mapa, el tram ja fet es torna gris; toca la línia d'un altre dia per triar-lo; **Treure el dia** escurça una travessa i **Ajuntar** uneix dies. A l'editor, el botó **Color** canvia el color del pla que edites (pla A, plans B, A+ o el dia).
- **1.20**: les funcions amb Claude fan servir **Sonnet 5.6** i **Opus 5.6** (qui tenia la versió 5.5 hi passa sol), amb una cerca al web més precisa. Si la resposta queda tallada o falta algun punt, ara t'ho diu. Al **núvol**, les rutes i els tracks molt grans ja es baixen sencers.
- **1.19**: **Faig tota la ruta i arribo a l'hora** calcula sempre el ritme que cal portar per arribar a l'hora posada (abans, si no canviaves l'hora d'arribada, feia servir el ritme de senderisme o el teu); avisa si l'hora no és possible. La mitjana que cal portar surt a la mateixa opció i a la targeta de la ruta.
- **1.18**: l'editor va molt més fluid en arrossegar el mapa amb molts camins i senders carregats.
- **1.17**: en connectar els waypoints automàticament, també es connecta l'últim encara que sigui on comença la ruta (rutes circulars); si la ruta no torna a l'inici, el botó **↩️ Tornar a l'inici** la tanca.
- **1.15**: Fita surt a **Obrir amb…** i **Compartir** del mòbil per als fitxers GPX, WPT i KML; a Android, **📍 Carregar waypoints** ja deixa triar els .wpt.
- **1.14**: a l'editor, canviar el **codi** dels punts de pas (P1, P4c…); a l'ordinador, **amagar el panell** de la ruta (◀ o Ctrl+B) i la llista de punts de pas ja no queda tallada.
- **1.14**: WPT de TwoNav/CompeGPS i OziExplorer (també en UTM) a **📍 Carregar waypoints**; a l'ordinador, també amb Fitxer → Obre.
- **1.13**: **carregar waypoints** (GPX o KML) per crear una ruta: connectar-los sols o a mà; a l'ordinador, arrossegant el fitxer al mapa; els que no són a la ruta es queden com a punts d'interès.
- **1.13**: toca un pla al mapa per veure'n el resum (ressaltat); en navegació, pregunta a la cruïlla de cada pla B i botó **🔀 Pla A ▾** per canviar de pla; fora la franja del límit i els plans B de sobre les pestanyes.
- **1.12**: el perfil al mapa es queda quiet a sobre del panell; si obres el panell, el tapa.
- **1.11**: la fitxa del client penja el track al núvol de Fita (pla de pagament) perquè l'enllaç «Descarregar el track» del PDF funcioni, i els avisos ja no parlen del token de GitHub.
- **1.9**: el perfil altimètric és només a sobre del mapa (també en navegació), amb la llegenda dels colors; ja no hi ha la pestanya Perfil. Al núvol, **☁️ Penjar totes les rutes del mòbil**.
- **1.7**: **perfil altimètric a sobre del mapa** (⋯ → ⛰️ Perfil), semitransparent, amb colors per obaga i solell, % de pendent o un sol color; a l'ordinador, **Esc** surt de la pantalla completa i **Configuració → Carpetes**.
- **1.7**: **☁️ Núvol** per als clients: entrar amb el correu i un codi, 2 rutes al pla gratuït i rutes il·limitades i tracks per a les fitxes al pla de pagament.
- **1.7**: plans B millors: dreceres que se salten un bucle o un cim i tornen al pla A; refugis i sortides a carretera només si s'hi arriba clarament abans que al final i baixant; desnivell més realista en corregir les alçades amb el model del terreny.
- **1.7**: el **Fast-track** busca per defecte el camí més curt (el més ràpid, preferint els senders senyalitzats); a «Quin camí busca» es pot triar el més suau.
- **1.7**: un sol botó **+ Nova ruta** (dibuixar, carregar un GPX o obrir una ruta); tocant la targeta de la ruta: editar, compartir, fitxes, canviar o tancar la ruta; el **resum del dia** (arribada, hora límit, marge i plans B) sempre a la vista; pestanyes curtes (Resum, Horari, Plans B, Capes); a **Les meves rutes**, tocar una ruta l'obre i la resta va al ⋯.
- **1.7**: pantalla pròpia per a l'ordinador (barra a l'esquerra, panell de la ruta fix i mapa gran), arrossegar un GPX per obrir-lo, dreceres de teclat i el programa **Fita per a Windows**.
- **1.7**: menys duplicats: el menú **Més** en tres grups (Preparar la sortida, Durant la sortida i Configuració), el 112 només al botó **SOS**, un sol **Desar** a l'editor, «núvol» en lloc de «repositori», **El meu perfil** per a les fitxes, avisos que no tapen els botons i camins molt més ràpids al mapa.
- **1.6**: «Compartir → Track GPX» deixa triar el pla: el pla A per al rellotge, cada pla B sol o tots junts.
- **1.3**: menys botons al mapa: **⋯ Més** agrupa Mostrar camins, Compartir i, en navegació, Noms i Meteo; **Ruta** i **On sóc** són un sol botó que canvia entre veure tota la ruta i anar on ets.
- **1.2**: en navegació, el botó ⛅ Meteo mostra al mapa la meteo dels punts que queden (icona, temperatura, hora d'arribada amb el ritme d'ara i vent mitjà/ratxa; si no n'hi ha cap a la vista, una franja a baix amb els tres pròxims); a Meteo sobre la ruta, el punt seleccionat sempre surt marcat.
- **1.5**: als sectors de Catalunya, el butlletí d'allaus de l'ICGC amb les seves icones (a l'app) i les pàgines oficials del BPA (a la fitxa del guia); mapa de fronts del dia de la sortida; el butlletí d'allaus surt com el del BPA (grau, situació primària i secundària, distribució per orientacions i cotes, mida, origen natural o accidental i tendència), a l'app i a la fitxa del guia; a la fitxa, el mapa d'avisos del Meteocat (Catalunya) o de Windy (fora).
- **1.4**: la fitxa tècnica del guia surt en PDF de diverses pàgines (pla A, mapes i fitxes dels plans B, A+, pla C, meteo, cobertura, allaus i annexos, amb els tracks adjunts; estil i material per categories com una fitxa feta a mà); «Compartir» envia un missatge per WhatsApp per als clients (trobada, meteo, roba, aigua, menjar, aparcament i enllaços) o el track; els punts automàtics diuen «Abans de la pujada» i se n'afegeixen a les cruïlles complexes.
- **1.2**: a Meteo → Neu i allaus, els problemes d'allaus del butlletí (principal i secundari, orientacions i altitud), la tendència i els últims 7 dies; al vent hora per hora, la ratxa es separa amb «/» (9/67).
- **1.1**: els camins es carreguen i es dibuixen molt més de pressa; en obrir l'app per primer cop es tria l'idioma i es carrega una ruta de mostra; visita guiada (també de la distància, el temps, el desnivell i la planificació) i ajuda a **Configuració → Ajuda** («Pregunta a Fita»), en els cinc idiomes.
- **1.0**: primera versió de Fita al núvol de l'equip.
