# Fita manual

<!-- English translation of ajuda.md (the original is Catalan). Same format: «paraules» and «porta» keys are not translated. -->

## Getting started
paraules: start, begin, how it works, what is it, tutorial, help, guide, guided tour, getting started, empezar, començar
porta: tour
Fita helps you plan mountain routes and follow them on the ground. The usual steps are:
1. **Create a route** (or load one as a GPX).
2. Check it on the map: times, elevation, plan Bs, weather, safety.
3. **Navigate** it on the day of the outing: the app shows where you are and warns you if you go off route.
To take a tour of the main buttons, tap «Take me there» and the guided tour will start.

## Find a place, a peak or a village
paraules: search, find, search box, peak, summit, village, town, mountain, place, area, go to, buscar, cercar, cim, poble
porta: cerca
On the main map, type the name in the search box at the top (for example «Pedraforca» or «Montserrat»). Peaks and massifs come first, then villages.
Tap a result and the map goes there. In the route editor there is also the magnifying glass, on the right.

## Create a new route
paraules: create, new, make a route, draw, plot, plan, new route, crear, nova, dibuixar
porta: nova
1. On the map, with no route open, search for the place (e.g. “Aneto”) and tap **+** → **Draw a route here**: the editor opens right there. It is also in **Routes → + New route**.
2. In the editor, the magnifying glass on the right finds another place; you can also move the map.
3. With **Draw**, choose whether you begin **From the start** or **From the summit** (first tap where you want to get to, then where you set off).
4. Tap the map to add points. With **On paths** the route follows the paths by itself; tap that button to switch to **By hand**, which draws straight lines between points.
5. When you're done, tap **Save** and give it a name. The app works out times, elevation, waypoints and plan Bs (if you don't want them, untick it under **⋯ → Name, date and times**).
You can also start by loading a GPX with **+ New route → Load a GPX**.

**Load waypoints** (GPX, KML or WPT from TwoNav/CompeGPS and OziExplorer, for example the points a client sends you): **+ New route → 📍 Load waypoints**, or in the editor **⋯ → Load waypoints**. On the computer you can also drag the file onto the map (if it only has waypoints). They appear as named markers: tap **Connect them automatically** (the route goes through them in file order, along the paths) or tap them one by one yourself (the route goes exactly there). When saving, the waypoints the route goes through become waypoints of the route with their name; the rest stay as points of interest on the map. You can rename or remove them in **Waypoints → Loaded waypoints**.

**From another app on the phone**: on a GPX, WPT or KML file (downloads, WhatsApp, email…), tap **Open with…** or **Share** and choose **Fita**: a track opens as a route; a file with only waypoints loads them in the editor to connect them.

## Bike routes
paraules: bike, bicycle, cycling, mtb, mountain bike, road bike, touring, cycle path, gravel, bici, btt
porta: nova
When you create a route, choose how you'll do it: **On foot**, **Touring**, **MTB** or **Road**. You can change it at any time in the editor: tap the bike button (or the walking one), next to the plans, and choose another. The route is recalculated for that type from the places you tapped; “Undo” puts it back. It also works with a route loaded from a GPX. In **Schedule**, only the time changes.
If you tap far from a road or path that suits your bike, the route goes to the nearest one, as it does by car.
- **Touring**: looks for signposted cycle routes, cycle paths, small roads and good tracks. It avoids busy roads and narrow trails.
- **MTB**: looks for tracks and trails and avoids tarmac. In **⋯ → How will you do it? → Maximum difficulty** you choose the hardest grade you want to ride (S0 to S3).
- **Road**: looks for quiet tarmac and avoids dirt.
The app doesn't send you riding where bikes aren't allowed if there is another option. If there isn't, it counts that stretch as pushing the bike. In the editor you can see how many kilometres are tarmac, dirt or unknown surface, and how many metres you'll have to push.
If you tap somewhere you can't leave by bike (the top of a cliff, a gully, a path that's too steep), the route **starts at the nearest place you can ride from**, and the app tells you. Fita checks the slope of the terrain and the difficulty of the paths: it never takes you down ones that are too steep. Any stretch that remains shows on the map: **orange** where you need to get off the bike, **red** where you shouldn't go.
**Plan Bs**: by bike they are longer, none makes you push the bike for more than 150 m and, if there's a **train station** nearby, it is suggested too.
**While navigating**: waypoints are announced 100 or 200 m ahead, depending on your speed, and you're warned sooner than on foot if you leave the route.
**Time**: flat distance and climbing are added together. Touring, 18 km/h plus 1 h for every 600 m of ascent; MTB, 16 km/h and 600 m; Road, 22 km/h and 700 m. In **Schedule → My pace** you can set your own, one for each type of bike.
The data comes from OpenStreetMap and doesn't always include the surface, the difficulty or whether bikes are allowed: check it and follow the signs.

## Load a GPX (for example from Wikiloc)
paraules: gpx, import, load, track, file, wikiloc, kml, download route, open file, cargar, carregar, importar
porta: gpx
1. In **Routes**, tap **+ New route** → **Load a GPX** (or **⋯ → Load a GPX** in the editor).
2. Choose the GPX file on your phone or computer.
3. A menu lets you choose what the app should do: import the GPX's own points, work out automatic waypoints, work out plan Bs and calculate the elevation with the terrain model.
4. Tap **Create** and the route is saved in **Routes**.
In the editor, **⋯ → Load a GPX** adds the track to the route you are editing (in an empty day or as a new day).

## Routes here: find signposted routes
paraules: routes here, find routes, signposted routes, waymarked, similar routes, ideas, other routes, gr, pr, sl, wikiloc, search routes, buscar rutas, buscar rutes
porta: aqui
Shows the **signposted routes** (GR, PR, local trails, EuroVelo, greenways, MTB…) that pass through a place, on Fita's own map.
1. Search for a place and tap **Routes here** next to the result. It is also in **+ New route → Signposted routes here** and, in the editor, in **⋯ → Routes here**.
2. Choose one in the list or by tapping it on the map. You see **the whole route**, with its distance, climb, time and profile.
3. Tap **Make it mine**: it opens in the editor as a new route, so you can trim it, change it and save it. If it is very long, you can take **only the part around here**.
If you move the map, tap **Search this area**. Variants and side paths are dotted and are not counted in the distance.
These are the routes in OpenStreetMap: check them on the ground, as some may be missing or may have changed. If you have a GPX from somewhere else, load it with **+ New route → Load a GPX**.

## Open, switch or delete my routes
paraules: routes, my routes, open, switch route, change route, list, delete, remove, rutas, rutes, esborrar, borrar
porta: vista:vlib
In **📚 Routes** (at the bottom) are all your routes.
- Tap a route to open it and make it active.
- To delete one, tap the bin and confirm. You stay on the list to carry on.
- The ✕ on the main map closes the active route and leaves the map with no route loaded.

## Edit a route
paraules: edit, modify, change, correct, fix, move points, editar, modificar, visit a place, detour, chapel
porta: vista:vedit
With the route open, tap **⋯** on the card at the bottom → **Edit the route**. On a computer, tap the card at the top.
At the bottom there is a card with the km, elevation and time of what you are editing, the plans and six tools. Below them it always says what to tap. When you touch the map, the card folds into a small strip so you can see the map; tap it, or the arrow, to bring the tools back:
- **Draw**: extends the route **at the end** or **at the start**. **On paths** follows the paths by itself; **By hand** draws straight lines.
- **Visit a place** (inside **Draw**): tap a place that is off the route (a chapel, a peak, a spring…) and the app adds the way there and back, without touching the rest of the route. If there is more than one way to do it, choose it on the card or on the map: **there and back** on the same path, **return another way** or **rejoin further on**, which skips a short stretch of the route but never a waypoint. It tells you how much longer the route gets, and **Add a waypoint there** marks the place. If no path on the map gets there, it says so and does not make up a line.
- **Move**: all the points of the route appear. Put your finger on one and drag it wherever you like: it stays where you leave it, without looking for a path. Zoomed out, only the ones that fit are shown; zoom in to see them all and be more precise.
- **Redraw**: changes a section. Tap where it starts, where it ends and then, point by point, where it should go; when finished, **Done**. Or tap **See options** and the app looks for other ways to get from the start to the end of the stretch.
- **Options**: when a new stretch is longer than 1 km, up to two more options appear in grey, with their time, km and ascent, and what they are better at (less climbing, less road, on a waymarked trail, shorter…). **Tap one** to switch the route to it, as many times as you like, and keep tapping the map: the chosen one stays. With **Save as plan B** you keep one as an alternative. If nothing appears, there is none different enough. For very long stretches an external service finds them and you need a connection. The yellow triangle warns of very steep stretches, according to the terrain model.
- **Delete**: one point, a section or the whole route.
- **Waypoint**: tap the route where you want it and name it. **Plans B and A+** can have waypoints too: choose the plan on the card, tap **Waypoint** and tap the trail. They show on the map (2D and 3D), in the **Plans B** tab with km, climb and time, as the next point when you follow the plan, in the GPX and in the guide's sheet.
- **Hazard**: tap the exact spot (on plan A, on a plan B or off the path), choose type and severity and describe it in one sentence. It shows on the main map, while navigating, in the briefing and in the guide sheet. To change, move or delete it, tap it with the same tool.
- **A, B1, B2…**: choose which plan you are editing; **+** adds one (plan B or A+). On a plan B, **Name and type** changes its details.
- **⋯** (or pull the card up) opens the rest: name, date and times, days and nights, waypoints, colour, reverse direction, GPX, waypoint files and similar routes. Under **Path to look for** you choose the **shorter** one (default: the quickest, along waymarked GR, PR and SL trails if they don't add much: at most 20% more time and 20 minutes) or the **gentler** one (avoids steep slopes even if it is longer).
- **↶** undoes the last change and **Save** saves it and recalculates everything. If you leave with **←** without saving, it asks whether to save or discard the changes.

## Split a route into several days
paraules: days, split, divide, stages, traverse, two days, several days, multi day, dividir, dies, días
porta: vista:vedit
1. In the editor, tap **⋯ → Days and nights**: there is one card per day (km, elevation and hours).
2. **Suggest**: choose how many days and Fita splits the route into days of similar hours; if there is a hut near the end of a day, the night goes there.
   If a stage is longer than 60 km, Fita asks when you save whether to split it into days. Over 200 km you can also save **Just the track** (quick, no waypoints or plan Bs, approximate heights): when you later split it into days and save, Fita adds the waypoints and plan Bs. There is no length limit.
3. Or **Add a night** and tap the spot on the route where you sleep: a tent is placed there.
4. **Drag a tent** along the route to move it (while dragging you see each day's km and hours). **Tap it** to name it (hut, campsite…) or remove it.
5. Tap a card to edit that day and save. It works the same for a new route and an existing one.
   To shorten a trek, tap the day and **Remove day**: that day and its route are deleted. To join days, **Join with day…** (or **All in one day**); removing a tent does the same.
6. On the map, tap another day's line to pick it. Outside the editor, the day buttons (Day 1, Day 2…) are below the route card. The map shows all days (the others dotted) and the tents. In **Schedule**, the **Trek summary** gives each day's start, expected arrival, km and where you sleep, with a warning if you arrive late or after dark; tap one to plan that day (each day has its own start and target time). Today's day is picked automatically from the date. If you change a day's date, the following days move with it.

## Line colours
paraules: colours, colors, colour, palette, change colour, plan A, plan B, A+, colors, colores, couleur, colore
porta: vista:vedit
In the editor, **⋯ → Colour** opens a menu with the colour of the plan you are editing: **plan A** (in a trek, that day's), **plan Bs** or **plan A+s**. Tap a colour or **＋** to pick any other; **Usual colour** puts it back.
The colours apply to all routes: the map, the editor, navigation and the map in the route sheets.

## Reverse the route direction
paraules: reverse, backwards, opposite direction, turn around, invert, invertir
porta: vista:vedit
In the editor, with **plan A** selected, tap **⋯ → Reverse direction**. Then save so that times and elevation are recalculated.
If you only want to do it in reverse today, there's no need to change it: while navigating, tap ⏹ → **Do it in the opposite direction**.

## Waypoints
paraules: waypoints, points, springs, cols, passes, peaks, point names, add point, punts de pas, puntos de paso
porta: vista:vedit
Waypoints (P1, P2…) mark important places: cols, springs, junctions, huts. The app can work out automatic ones when you save: peaks, cols, springs, «Before the climb» (to drink, take off a layer and regroup), rest stops and **complex junctions**, where it is easy to take the wrong path and the group must be regrouped.
- **You choose what the app works out**: waypoints (with **junctions** or without), plans B, both or nothing. It asks you when you save a new route. For a route you already have: in the editor, **⋯ → Automatic points and plans → Work it out now**; they are added to the ones you have. If a route already has too many junctions, **Remove the junctions**, in the same place, removes them all at once.
- If several points have the same name, the app adds a letter: **Junction-a**, **Junction-b**…
- The map shows the **full name** of each point. Where several are very close together, you see the code (P5) until you zoom in. To see only the codes: **Maps and layers → Point names**. While navigating, it's a separate choice.
- To add one by hand: in the editor, **Waypoint** and tap the route.
- To change its name, icon or code, or remove it: **⋯ → Waypoints** in the editor.
- What you will explain along the way is prepared in **More → Briefing and talking points**.

In the editor, under **Waypoints**, you can also change the point's **code** (P1, P4c…): it's what appears on the map, in the schedule and on the sheets; the point's notes follow it. You can also change the code and the name by tapping the point's icon. If the new code already belongs to a later point, that one and the ones after it **move up one number**. **Number in order** sets them back to P1, P2, P3… from top to bottom.
## Distance, time and elevation
paraules: distance, time, hours, duration, elevation, ascent, descent, climb, kilometres, km, how far, how long left, done so far, profile, distancia, tiempo, desnivel, distància, temps, desnivell
porta: pestanya:final
In the panel below the main map, the **📏 Summary** tab shows the kilometres, hours and elevation of the route: the total, what you have already done and what is left to the end (or to the point you choose). While you walk it updates by itself with the GPS.
Drag the panel up to see it all.
**Profile on the map** (also when navigating): tap the small profile on the route card, or **Maps and layers → Profile**: it shows or hides the elevation profile under the map, semi-transparent. It can be coloured by **Shady / sunny side**, **% gradient** or **Single colour**. Moving the mouse or your finger along the profile shows that point on the map, with altitude, km and gradient; tapping it centres the map there.

**Tap a plan on the map**: tap the line of plan A or of a plan B (or A+) to see its summary: km, elevation, time on the move, where it leaves and rejoins, and how much you gain or lose compared with plan A. The tapped plan is highlighted and the rest is faded. Tap it again (or ✕) to clear it. Where two plans share a path (e.g. a plan B that returns along plan A's path), the first tap picks plan A, the second plan B and the next one clears it.

**Where elevations come from**: from **each country's official terrain model**, laser-scanned in Spain, France, Switzerland, Austria, Norway and many others. The profile, ascent, times, contour lines (every 10 m when zoomed in), slopes over 30° and 3D all come from it. Where there is none, Fita uses a satellite model: the elevation is **approximate** (shown with **≈**) and, in forest, it can be a few metres too high. If one of your routes has old elevations, **Recalculate** appears when you open it: it changes elevation, ascent and times, and leaves the track and the points as they are. Ascent counts every climb of 3 m or more, like a barometric altimeter. And when you finish, the ascent in **Actual activity** is counted again with the terrain of where you really went.

**Plan Bs when navigating (as in TwoNav)**: about 150 m before a plan B junction, Fita asks whether you want to take it. **Yes** → it follows plan B (highlighted on the map, with km, time and arrival counted along plan B). **No** → that plan B is skipped for this outing. With the **🔀 Plan A ▾** button while navigating you can switch plans at any time. In **Settings** you can turn the question off or change the distance (100, 150 or 300 m).

## Planning: passing times and turn-back time
paraules: planning, plan, schedule, timetable, passing time, turn-back time, turnaround, cut-off, pace, sections, what time, arrive, planificación, horario, planificació, horari, hora límit
porta: pestanya:trams
The **🕒 Schedule** tab, in the panel below the main map, is the timetable of the outing: for each section and waypoint, the time you will get there at your pace and start time, and the **cut-off time** at each point: the latest time you can pass it and still reach the end when you want.

**Tap a point** in the sections table and the map (2D or 3D) goes there: it is marked in orange on the map, on the profile and in the table.
- On the day, compare the real time with the planned one and you know at once whether you are on schedule.
- Start time, pace and stops are changed in the editor, under **Name, date and times**.
- The summary at the top of the panel tells you when you will arrive and, if you are running late, which plan B suits you and until what time you can decide. If the route doesn't fit in one day, it tells you that too. Tap it to open the planning.
- **🥾 Paths and difficulty** (below the schedule): the route's SAC difficulty grade (T1 to T6, and via ferratas), with a mark on each section of T3 or harder, and the waymarked trails you follow (GR, PR…), in order. It warns you about sections on unmarked paths. The data comes from OpenStreetMap. If you tick **Time according to path difficulty**, difficult sections count more time in the schedule (T3 +20 %, T4 +35 %, T5 +55 %, T6 +75 %, via ferrata +50 %, only on the difficult part); with «I do the whole route and arrive on time» the arrival does not change and the required pace adjusts.

## The route screen
paraules: open route, card, panel, close the route, where is, menu, buttons, screen, small profile, plans, ruta oberta, ruta abierta, targeta, tarjeta
porta: pestanya:final
With a route open, the map fills the screen. At the bottom is the route card: name, km, elevation gain, hours, profile and plans.
- Tap **A**, **B1**, **B2**… or the line on the map to see each plan. Tap again to stop highlighting it.
- **Pull the card up** (or tap its handle or its name). A second tap, or tapping the tab that is already open, opens it fully; a third one, or touching the map, closes it. It has: Summary, Schedule, Plan Bs, Weather, Snow, Safety and Sheets.
- **⋯**: edit, share, briefing, reverse direction, switch route and all menus.
- At the top: **✕** closes the route (it stays saved in Routes), the **magnifier** searches for a place and **SOS** opens the emergency page.
- On the right: where you are or the whole route, maps and layers, and 3D.
- **Pull the card down** (or tap the map) to see more map: its name stays. Tap it, pull it up or tap the map again to bring it back with the profile. On a computer, if you close the profile, the **Profile** button at the bottom of the map opens it again.

## Maps and layers
paraules: map, maps, layers, topographic, satellite, aerial photo, icgc, ign, opentopomap, change map, base map, mapas, capas, mapes, capes
porta: capes
**Panels open and close with your finger**: drag them up to see more and down to collapse or close them; they follow your finger and settle at the nearest position. It also works from inside, once the list is at the top.

With **two fingers** you can rotate the map, tilt it (drag both up or down) and zoom, in 2D too; on a computer, drag with the right button. The red and grey needle puts north back at the top.

Tap the layers button (on the right of the map). You will find:
- **The map**: a sample of each map for the area you are viewing (ICGC in Catalonia, IGN, aerial photo…) and of the worldwide ones. Tap one to switch. By default it is the same all over the world (Fita map: relief, contour lines, woods, rivers and peaks), and the one you choose stays until you change it. From very far away you see a world map with countries and seas, and the detailed one appears as you zoom in. It shows road numbers (motorways in blue; the others in the colour of the road): from far away, only the main ones. And the kilometre markers (“km 8”): in **Spain** and **France**, the official ones (IGN); in the rest of the world, where OpenStreetMap has them: from far away, one every 10 or 5 km; close up, all of them.
- **Layers**: **slopes over 30°** (tap 30–35°, 35–40°, 40–45° or > 45° to choose which are drawn), paths and trails, Strava heatmap and **coverage for emergencies**, all over the world (see below). The slope layer comes from the terrain model: it is a guide and does not replace the avalanche bulletin.
- **Coverage for emergencies**: yellow where at least one operator has coverage; striped where it is doubtful; no colour where there is probably none or nothing is known. In Catalonia it is the official 112 map; in France and Switzerland, the operators' maps; in the rest of the world, a **Fita estimate** from known masts and the terrain. It is always theoretical: in remote areas, carry a satellite communicator.
- **Places and services**: icons for restaurants, bars, food shops, toilets, car parks, petrol stations, pharmacies, accommodation, campsites, viewpoints, picnic areas… They appear as you zoom in. **Tap one** to see its name, opening hours, phone and website (if someone has added them to OpenStreetMap; this needs a connection), and how to get there **On foot** (see “Going to a place, on foot or by car”) or **By car**. Only with the **Fita Map**, in 2D and 3D. In the editor you can see them, but tapping the map still draws.
- **Terrain names**: farmhouses, chapels, castles, caves, springs, local place names, ridges… They appear as you zoom in. In **Catalonia** they come from the ICGC; in **Spain**, from the IGN; in the rest of the world, from OpenStreetMap. **Tap one** to see what it is and how to get there. Turn them off with this same button. Only on the **Fita Map**, in 2D and 3D, and on the sheets too. They are saved with **Download maps**.
- **Avalanche zones** (Catalonia): where avalanches have run or could run, from the ICGC map. It isn't today's danger: the bulletin is in **Weather**.
- **The route**: **colour by steepness** (green, under 10 %; yellow, 10–20 %; orange, 20–30 %; red, over 30 %), plans B and A+, direction arrows and tricky passages. When navigating, also the point names and weather.
- **Profile**, **Compass** and **Download maps** for use without coverage.
- **Opacity**: two sliders, one to fade the **map** and one to fade **plan A**. Maps of other countries appear by themselves, among the samples at the top, when the map is in that country.
- The **Fita Map** is drawn by your device's graphics card: zooming is continuous, and names and roads always show at their proper size. If it looks wrong or the device gets hot, turn off **Fita Map on the graphics card** in **Settings** (Controls). The other maps are images and work as always.

## Your maps
paraules: importar mapa, mapa propi, mbtiles, pmtiles, osm, openstreetmap, sense cobertura, offline, alpina, cdem, importar mapas, import map, own map, importer carte, importare mappa
porta: capes
In **Maps and layers**, tap **Your maps** (the box with the +) and **Choose a file**. Fita opens **MBTiles** and **PMTiles** maps, both image maps and **OpenStreetMap** ones.
- The map is stored on this device: it works **offline**, also in the editor and in 3D. It is not included in the backup.
- It appears in **Maps and layers** with the others. Outside your map's area, Fita shows the usual map.
- To rename it, tap its name in the list. To remove it, tap the bin twice.
- **Where to get an OpenStreetMap one**: on BBBike you pick the area; Geofabrik has whole regions and countries.
- OpenStreetMap maps usually have no **contour lines**.
- TwoNav maps (.rmap), its terrain (.cdem) and Garmin maps (.img) cannot be opened: they are those brands' own formats.

## Going to a place, on foot or by car
paraules: a peu, amb cotxe, conduir, carretera, en coche, by car, drive, en voiture, in auto, caminar, com arribar, anar a un lloc, indicacions, tornar al cotxe, font, refugi, a pie, cómo llegar, on foot, directions, à pied, itinéraire, a piedi, ferri, ferry, vaixell, barco, bateau, traghetto, by bike, cycling
Fita works out how to get to any place on the map from where you are, walking or driving.
1. Tap an icon (a water source, a restaurant, a car park…) or **press and hold** any point.
2. Tap **On foot** or **By car**. You get the blue line, distance and time. On foot, also the height gain: it prefers signposted trails and uses your own speeds. By car, the arrival time.
3. Tap **Let's go** to open the **navigation view**: a tilted map that turns with you; at the top, the **next turn** (how far, which way and the street name; at roundabouts, the exit number) and at the bottom, your arrival time. If you leave the line, it finds a new way. It tells you when you arrive. To go back to the normal view, tap the **✕** at the bottom.

- **Voice**: the app speaks the turns. The speaker at the top turns it on or off.
- **Zoom**: zoom as much as you like, the map keeps following you and stays as you set it. If you move the map with one finger it stops following; it comes back by itself after 10 seconds, or at once with the **target** button, which also returns to automatic zoom.
- **More map**: the **⌄** arrow folds the card into a single line. While navigating, the **⌃** arrow opens the details.
- **Switch between “On foot” and “By car”** on the same card, without looking for the place again: it uses the same start and, once both are done, you can compare them.
- **Going from one point to another**: pick the place you want to reach, tap **Change start** and then tap your starting point on the map. **Start from where I am** goes back to the GPS.
- If you were following a route, on arrival there is a **Back to the route** button. On the way, the app does not warn that you are off route (with the phone screen off, it still may).
- **By bike**: choose the type (cycle touring, MTB or road) on the same card. The route starts and ends where you can ride, and the card tells you how many metres you have to walk at each end.
- **By car**, the time is approximate: it comes from the type of road, the bends and the junctions. It **knows nothing about traffic** or closed roads, or which lane to take. It tells you about tolls, whether it ends on a track, and how close to the place the car gets.
- **Without GPS**, tap your starting point on the map. On foot, if you have a route open nearby, it starts from its nearest point.
- You need a **connection** the first time, or, on foot and nearby, the maps of the area downloaded. **There is no distance limit**: on foot it tells you how many days it takes, even for thousands of km. Far away it follows long-distance trails and small roads, and uses ferries. Beyond 500 km, an approximate line comes first, in **light blue**, and while you look at it the whole real way is worked out: it can take a little while, and the card shows the percentage. If a section could not be downloaded, it stays light blue and gets refined on its own, starting where you look. If there is an ocean in between, it works it out in a straight line, without drawing any path. For a real multi-day trek, build it in the editor.
- Paths come from **OpenStreetMap**: if one is missing it can't be found, and the app says so instead of drawing a straight line. Before you set off, check whether it warns about very steep parts or roads with traffic.
- If it is far, the **approximate route** comes first and the card says “Working out the exact way…” while the detail downloads. If the connection is not up to it, you keep the approximate route and the card tells you.
- **Alerts on the way**: the sections you should know about before you go are drawn **in red**, with a triangle. Tap it to see why: unpaved, ford and, on foot or by bike, fast road or tunnel. By bike, also where you have to get off and very steep climbs and descents. The card lists them: tap one and the map goes there. While navigating, it is spoken a little before you get there. They come from OpenStreetMap: **there may be dangers it doesn't show**, and the state of the surface is not known.
- **Ferries**: if you have to cross the sea, the ferry part is drawn as a dashed line with a boat. The card gives the journey step by step, on foot and by car: to the port, the ferry and to the place, with the km and time of each part. It shows which ports the ferry links and, if OpenStreetMap has them, the line, the operators and the duration. Check timetables and prices before you go: the app doesn't know them.

## Coordinates of a point (UTM)
paraules: utm, coordenades, latitude, longitude, position, long press, press and hold, exact point, zone, coordenadas, coordinates, grid reference, coordonnées, coordinate
**Press and hold** on the map to get the **UTM** of that exact point, anywhere in the world, with its zone and band (e.g. 31T 442522 4674094), plus latitude and longitude. On a computer, right-click.
- Tap either one to **copy** it. **Share** sends it with a link to the map.
- It works on the 2D and 3D maps, while navigating and in the editor, also **offline**.
- For more precision, zoom in before you press. The green circle marks the point. To close it, tap the map or the ✕.

## 3D map
paraules: 3d, 3D, terrain, 3d view, 3d map, tilt, rotate map, relleu, relieve, relief, rilievo
porta: 3d
Tap **3D** (on the right of the map, below Maps): it opens on the same area you were viewing, with or without a route (e.g. search for “Aneto” and tap 3D). Your chosen map is draped over the terrain, with the route for every day, the plan Bs, the points and where you are (GPS).
- **Everything works as in 2D**: searching, changing maps and layers, paths and trails, and tapping a line to pick **plan A, B or A+**.
- **On a computer**: the round control at the bottom right rotates (◀ ▶) and tilts (▲ ▼) the map; hold it down to keep going. The needle in the middle puts north back at the top. You can also drag with the right mouse button.
- **Navigating in 3D**: enter Navigate with 3D open (or tap 3D while navigating). The map follows you and turns the way you walk, with the same junction and off-route alerts. If a wall blocks the view, it looks from higher up.
- With **two fingers**: drag up or down to tilt it and twist them to rotate it. The red and grey arrow (shown when the map is rotated) puts north back at the top; while navigating, a second tap makes it turn with you again.
- **Names**: route point names stay readable even when they are behind a mountain (the point looks fainter). Peaks, passes, huts and villages stand upright on the terrain; turn them off in **Maps and layers → Names in 3D**.
- **2D** goes back to the normal map, in the same place.
- It works without coverage if you have downloaded the route's maps (**Maps and layers → Download maps**): the terrain is included. Routes downloaded before 1.28 need downloading again.
- 3D uses more battery than 2D.

## Show paths and trails
paraules: paths, trails, gr, pr, sl, footpaths, tracks, show paths, waymarks, osm, caminos, senderos, camins, senders, cycle routes, eurovelo, greenway
porta: marca:m-cam
In **Maps and layers** (the layers button, on the right of the map), **Paths and trails** shows or hides OpenStreetMap paths and the official GR, PR and SL trails.
- Paths appear by themselves: from far away you see the main roads and, as you zoom in, the smaller ones, the tracks and the footpaths. Waymarked trails show up closer in (about 5 km across).
- **How to tell them apart**: a track is a sand-coloured line with a brown edge (lighter if paved); a footpath, a dark dashed line; steps are dotted, and pavements and cycle lanes in towns are thin grey.
- **Trail names**: each trail shows its code (GR 11, PR-C 13) or, if it has none, its name as it appears on the signs. **Long-distance trails** in other countries that are not GR (such as the Lycian Way, “Likya Yolu”, in Turkey) are purple and show from far away; local trails are grey.
- **Cycle routes** (another switch in **Maps and layers**): signposted EuroVelo, greenways, regional and MTB routes, in teal and with a bike, their code and name. If you don't change anything, they appear on their own when the route is by bike.
- **When several routes share the same path** you see them all, each in its own colour, side by side. Close up, walking routes run on one side of the path and cycle routes on the other. Each route shows its code; if you zoom in a lot, the names are written along the path (cycle routes, in full).
- The areas you look at are saved so you can see them without signal.

## Navigate a route
paraules: navigate, follow the route, gps, where am i, guide, alerts, off route, lost, navigation, navegar, on sóc, dónde estoy
porta: nav
1. Tap **➤ Navigate** (at the bottom).
2. The map goes full screen, tilted and turned the way you walk, like a car sat nav, and follows you. The **red and grey needle** makes it flat with north up; another tap goes back to the walking view. This is the 2D map: there is no relief and it is lighter on your phone than 3D.
3. If you move the map with your finger, it stops following you; tap the green button at the top right (**Where I am**) to go back. The **compass** is in the same column. After 10 seconds it goes back by itself; you can turn that off in **Settings → Controls**.
4. In **Maps and layers** you can show or hide the **point names** and the **weather at the remaining points**.
5. **SOS** opens the emergency page; the back arrow returns you to navigation.
6. **Pause** (bottom right) turns off the GPS and the alerts to save battery while you rest; **Resume** turns them back on. While paused, the app can't warn you if you go off route: on Android it reminds you after half an hour and after an hour.
7. If you walk **the opposite way** (for example, starting a loop from the end), after about 100 m it warns you that you are **off route**, even if the path is the same, and counts nothing until you go the right way again. If you want to do it in reverse, tap **Yes, guide me in reverse** and everything is recalculated in reverse: next point, kilometres, times and plans B. You can also do it by hand with the ⏹ button → **Do it in the opposite direction**. The saved route doesn't change: when you restart it, or the next day, it's back to how you planned it.
**Finish the route** (⏹ button) stops the clock and leaves the summary as it is; if you start it again, it begins from zero.
Nothing is counted until you tap **Start** and you are on the route: before that, the panel tells you where the start is and sums up the whole route. When you start, the map zooms in (level 19; you can still go a little closer with **+**). If you join halfway, the stretch before doesn't count as done.
The app warns you if you go off route (from about **30 m**; you can change it to 45 or 60 m in the alerts, in **Settings**) or reach a waypoint. On Android it keeps working with the screen off.
After “End of the route” it no longer warns that you are off route, so you can walk to the car. GPS and recording go on until you tap ⏹.

## Outing report
paraules: report, outing summary, actual time, planned, delay, late, stops, heart rate, watch, tcx, statistics, compare outings, pdf
porta: mes
When you finish a route, Fita compares what was planned with what you did. Tap **View the report** at the end, or open it any time in **More → Activities → Outing report**.
- **Map** of the path you actually took, from the recording, with the planned one underneath, the stops and any stretches off the path.
- **Schedule by point**: planned time, actual time and the difference in minutes at each point.
- **Time for each leg**: bars for planned and actual, not counting stops.
- **Where the minutes come from**: how much is due to starting late, pace, stops or a change of plan.
- **Stops** of 3 minutes or longer, with the place, and whether they were in the schedule.
- **Actual pace** on the flat, uphill and downhill, compared with the calculated one.
- **Safety margin**: the time left before the cut-off time at each point, and whether you left the path.
- **Heart rate**, if you have it: live from a watch or chest strap over Bluetooth, or by importing the watch activity (.tcx or .gpx) in **More → Activities**. It is saved on the phone only.
- **Notes** on the group, the path condition and what to improve.
- **For next time**: a summary worked out from the figures, without AI. **Use this pace** puts that day's pace in **Schedule → My pace**; it applies to all your routes and asks you to confirm.
To get everything you need to **record the activity** (it asks when you start). Without recording, there are only the times at each point. Every outing is saved on this phone: if you repeat the route, you can compare them. With **PDF** you download or share it.
The total time is that of the recorded activity. If you left it recording after arriving, the report says how many minutes that was.

## Zoom while navigating
paraules: zoom, zoom in, zoom out, scale, navigation, zoom level, apropar, acercar, recenter, recentre, map jumps back, map moves by itself
porta: conf:control
In **Settings → Controls** you can choose the map zoom when navigating (14 to 20; default 19). If you go fast (bike, car), the map zooms out by itself. Each route starts with this zoom; changes you make while walking apply to that route. There is also **Go back to my position by itself after moving the map**: **Only while navigating** (default), **Always** or **Never**. When it goes back, it does so after 10 seconds.

## GPS and location
paraules: gps, location, position, permission, can't find me, locate, ubicación, ubicació
porta: mes
GPS is switched on and off in **More → GPS**.
- If it can't find you, check that the app has location permission (on the phone, in the app's Settings; on a computer, in the padlock icon of the browser).
- On a computer the position is approximate (it has no GPS): to navigate outdoors, use your phone.
- **More → Test the alerts** lets you check that the alerts sound.
- If you pass the points and the alert sounds but **you hear no voice**: on the same tab, under “Native service”, check the **Voice** line. The phrases for the route are recorded automatically when you start (it says how many), and after that you need no signal. If it says the voice is not installed, install the voice for your language in the phone settings (Text-to-speech). The voice uses the media volume and, if Bluetooth headphones or a speaker are connected, it comes out there. **Copy the log** shows what each alert said and where it played.

## Weather
paraules: weather, forecast, rain, wind, temperature, storm, radar, weather warnings, meteo, tiempo, temps, pluja, lluvia
porta: vista:vmet
**⛅ Weather** (at the bottom) has four tabs. The route needs a date and start time.
- **Summary**: at the top, **a sentence that compares the weather with your schedule** (for example, “Good, if you finish before 14:00”), in green, orange or red. It's guidance: the decision is yours. **Where you'll be each hour** shows all 24 hours of the day: the sky, the degrees and the wind (mean/gust) at the point where you'll be. Swipe it to see the small hours or the night; the hours outside the route are in grey. Below, what to keep in mind (wind, rain, cold or heat, and when it gets dark) and what to do. **Message for the group** prepares the text for your clients: check it and send it on WhatsApp. The snow level and clouds are folded at the end. If the day comes out in red, one button opens the route's plans B and **Change day or time** lets you move the outing right there and checks the weather again.
- **Points**: the forecast at each point for the time you will pass, on the map and in a list. Tap a point to see all its details. If it is **freezing** or there is snow (❄), it is marked. If you choose another day, you see what the route would be like that day, at the same times. During the route, **You are here** marks which two points you're between, the weather there now and how far it is to the **next point**, shown in green.
- **Radar**: the **official warnings** (AEMET) for the area, the rain radar, the warning maps and the fronts. Move the radar with one finger and zoom with two (while navigating, use two fingers: one finger scrolls the panel); the buttons take you to the route, the region or the whole world, **Animation** shows where the rain is heading, and the **key** for rain and snow is below.
- **Snow**: the official avalanche bulletin, the centimetres of snow on the ground in the area and the route map.
At the top there is the button to **update** and the **magnifying glass**, to see the forecast where you are or anywhere in the world.
At the bottom of each tab, **How to read it** explains the colours and arrows, and **Other forecasts** takes you to Meteocat, Meteoblue, Windy and AEMET.

## Snow on the ground in the area
paraules: snow, snow depth, how much snow, new snow, snowshoes, ice, stations
porta: sec:vmet:fm-neu-c
In **⛅ Weather**, the **Snow** tab tells you in one line how many centimetres of snow are on the ground in the area now. Tap it to see where they come from:
- **What the avalanche bulletin says** for the route's area, if it gives the depth (for example, “less than 10 cm at about 2,000 m”), with the original sentence translated and its source. In Catalonia, the ICGC bulletin; elsewhere in Europe, each country's service, when the text mentions it.
- **What nearby stations measure**: up to five, within 45 km, with their altitude. Available in **Catalonia** (Meteocat), **Switzerland** (SLF) and the **United States** (SNOTEL).
- If there is neither, what the **model** gives at the highest and lowest points of the route, and the app says so.
It is saved with the route so you can see it without coverage.

## Snow and avalanches
paraules: snow, avalanche, avalanches, winter, bulletin, avalanche danger, avaluator, snowshoes, ski, neu, allaus, nieve, aludes
porta: sec:vmet:hivern-card
**⛅ Weather → Snow** shows, first of all, the full **official avalanche bulletin**. Below it are the centimetres of snow in the area and the **route map**, with the level, what to do and the exposed sections:
- The **official bulletin** for the area (EAWS) on an interactive map, or an estimate from the weather where there is none. The European service covers almost all of Europe's mountains. In the **United States** you get the danger level for the area (Avalanche.org) and a link that opens the full bulletin, with the problems, aspects and elevations. For Canada, New Zealand and Japan there is a link to the official bulletin. In **Switzerland** you get the full SLF bulletin: where the danger is, the problems with their size and release type, and the explanations translated (the original is one tap away). Below, it says until when it is valid: if it has **expired**, it is marked.
- **If the bulletin can't be read** (the service doesn't respond or has changed), the app says so, gives you the official link and makes the estimate from the weather. It never shows an old bulletin as if it were today's: before you go out, always open the official one.
- If there is no **bulletin for the day of the outing**, the closest one is shown (up to 10 days) with a notice saying which day it is from; the map uses the worse of that bulletin and the weather estimate. The guide's sheet warns about it too.
- The bulletin's **avalanche problems** (main and secondary), with the aspects and elevations where they are, the **trend** and the danger level of the last 7 days.
- The route's **aspect and elevation rose** (small inside the map, bottom left; tap it to enlarge it), release zones and possible runout paths.
- The **Avaluator**, with the field observations you tick. It shows folded with the result; tap it to open or close it.
It is an aid: it does not replace your judgement or official information.
On a multi-day trek, pick the day with the **Day 1, Day 2…** buttons: the avalanche map draws that day's route and crosses it with the bulletin.

## Safety and tricky sections
paraules: safety, danger, tricky sections, exposed, scrambling, chains, via ferrata, difficulty, seguretat, seguridad, perill, peligro
porta: vista:vseg
In **More → Safety** the app looks for tricky sections on its own: from the map (equipped passages, via ferratas, poorly marked paths, fords…) and from the terrain (very steep slopes or exposed sections). You see them **numbered on the map**, in 2D or 3D, and below it **one at a time**: swipe or tap a number.

- **Put on the map**: you accept it. It shows on the main map, in navigation, in the briefing and in the **guide sheet**. Its number goes from hollow to filled.
- **Discard**: it isn't there or you don't need it. You can get it back in **All hazards → Discarded**.
- The **number** is the order in which you meet them along the route. If several are the same (e.g. three fords), you can accept or discard them all at once.
- **Note**: what the section is like, gear, where to belay… It goes in the guide sheet.
- The number next to **Safety** is how many are left to review. Until you accept them, they show nowhere else.

Add your own in the **editor**, with the **Hazard** tool. If the app finds nothing, that does not mean there are no difficulties.

On the map they are the **triangles** (dots from far away): **tap one** to see right there what the danger is, how serious and where. **See more** opens it in Safety.

## Briefing and talking points
paraules: briefing, talking points, explain, script, points of interest, geology, wildlife, fauna, flora, plants, heritage, landscape, history, find information, explicacions, explicaciones, patrimoni, inaturalist, foto, fotos, photo, bolets, setas, mushrooms, translate, translation, language, traduir, traducir, remove, deselect, identificar, càmera, espècie, cámara, especie, identify, camera, species, identifier, espèce, identificare, specie, serp, escurçó
porta: vista:vguio
In **More → Briefing and talking points** you prepare **what you will explain and where**. You see the route map with the talking points numbered, in 2D or 3D, and below it one at a time: swipe or tap a number.

- **Add one**: tap **New** and then the place on the map. Choose the topic (geology, wildlife, plants, heritage, landscape or other), add a title and what you will explain and, if you like, a question for the group. While you write it, tapping the map moves the point. **Suggest a text** fills in what the sources say about that place.
- **Look up a species or a place by name**: in **New**, choose Wildlife or Plants and type what you've seen, for example “great tit”. The ones with that name appear with a photo; tap yours and Fita adds the explanation and the picture. The scientific name works too, and it often gets it right even if it's misspelt. With the other topics it looks for places and things by name.
- **Identify with a photo**: in Talking points, tap **Identify** (or the camera button in **New**, with Wildlife or Plants). Take a photo or choose one, frame it, and you get up to three possibilities, each with a photo to compare. If it's one of them, tap **This is it** and Fita adds the explanation. It's free, needs no key, and the photo never leaves your device. The first time you need to download about 200 MB; after that it works **without signal**. It's more accurate online, because it compares with the species seen nearby (iNaturalist is asked about the area, without the photo). Close, sharp photos work best. **Never rely on the photo to touch a snake or to eat a mushroom or a plant**: it can be wrong.
- **In one place or the whole route**: a bird isn't always in the same spot. With **Whole route**, the explanation appears in the list, in **Explain** and in the sheet, with no point on the map.
- **Find points of interest**: choose the topics and the app searches along the trail, anywhere in the world. Suggestions have a hollow number: **Add**, **Edit** or **Discard**. Only the ones you add go on the route. **Remove from route** does not delete it: it goes back to the list and you can add it again. In **All** you do it by tapping the circle on each one. If you search again, the ones you had discarded or deleted for those themes come back.
- **Where it comes from**: the full Wikipedia article (your language, the country's and English), picking what it is, its **history** and **what it is like**; Wikidata (period, style, architect, protection), OpenStreetMap, Macrostrat's geological maps and species seen on **iNaturalist** and GBIF. In Spain, also the IGME sites of geological interest and, in the province of Barcelona, the Provincial Council's Cultural Heritage Maps. The search uses the trail's coordinates, not the names of the points. Every text shows its source: check it before you explain it.
- **Photos**: places and species have an example photo to help you recognise them, with its author and licence. Tap it to enlarge it. Photos of the talking points you add are saved on the phone and show **without coverage**. Not all have one: only openly licensed photos are used.
- **Plants and wildlife on the map**: species someone has seen **right by the trail** (within 300 m) appear on the map where they were seen, with the talking point and an openly licensed photo. They are verified iNaturalist observations. Animals move: they may or may not be there. The location of threatened species is never shown.
- **In your language**: if the source is in another language, the text is translated automatically into the app's language, with no key or account. Below it says it is an automatic translation, and there is **View original**. If you change the app's language, they are translated again. What you wrote yourself is not touched. There is a daily limit of free translations; if it runs out, you see the original until the next day, or you can translate it with your Claude key.
- **Anywhere in the world**: Wikipedia, Wikidata, OpenStreetMap, Macrostrat, iNaturalist and GBIF work everywhere, also in the country's language. It also looks for **well-known peaks, lakes and glaciers nearby**, up to 10 km away, with their distance from the trail. Local sources (IGME, Barcelona Provincial Council) are added where they exist.
- **See the whole map**: tap the map to collapse the panel; tap again to open it. You can also tap or drag down the small bar at the top of the panel. When collapsed, the name and the arrows stay. **Safety** works the same way.
- **Other species** of the area and of the route's altitude appear in the list with no fixed place; use **Put it on the map** if you like. It also marks where the trail goes **from the sunny side to the shady side**. In winter there are fewer flowers and insects.
- **All at once**: in the list, **Add all** puts the suggested species on the route.
- **Mushrooms**: it says what they look like and where they live, but not whether they can be eaten. A photo is not enough to identify them.
- With a Claude key (Settings), **Search the web too** finds more places and **Write the text** words it for saying aloud, always with the source. It uses your key's credit.

What you add appears on the **main map** (tap the icon to read it there), in **Explain** while you navigate and in the **guide sheet**, with a map and a list. You can hide it in **Maps and layers → Talking points**. The notes you had on waypoints are here too.

The **Briefing** tab is the script for before you start walking: introductions, where we are, route details, gear and group rules.

## Emergencies and 112
paraules: 112, emergency, sos, help, accident, rescue, phone, coordinates, emergencia, emergència, rescate, rescat
porta: vista:v112
The red **SOS** button (top right) opens **Emergencies 112**: where you are (coordinates to read out), 112 coverage along the route, the PAS protocol, phone numbers and nearby services.

## Client sheets
paraules: sheet, sheets, client, clients, customer, pdf, print, technical sheet, briefing, share with clients, ficha, fitxa, cliente
porta: vista:vfit
In **More → Sheets** you prepare the **client sheet** and the **guide's technical sheet** for the active route: kit, food and water, weather, alternative plan, price and conditions, phone numbers… They can be printed, saved as PDF or published with a link to send to clients.
The guide's name, phone, company and qualification are entered once in **Settings → My profile** and appear on every sheet automatically. On the sheet, under «Guide and company», change them only if an outing is different.
The **guide's technical sheet** comes out as a multi-page A4 PDF, like a hand-made sheet: a cover with logistics, kit and safety; for each day, plan A with cut-off times and a column for the actual time, the profile, the plan B map with key points in UTM and a card for each plan B; the A+ plans; plan C; the day's forecast (as in the Weather tab), hour by hour, the weather on the route, the area's weather warnings, the fronts map and decision thresholds; 112 coverage; the avalanche bulletin with the main and secondary problems clearly highlighted (whenever the area has one), and annexes for reconnaissance and delicate sections. The GPX tracks are attached inside the PDF. At the end of the form there are fields for the overnight stay, vehicles, when the Bs apply, thresholds and reconnaissance.

**With a weak signal**, the sheets still come out: if nothing arrives within a few seconds, they are made with what is there, and you are told that the background map, the photo, the warnings or the avalanche bulletin may be missing. If you have already downloaded the topographic maps of the route, they are used.

## Share a route (WhatsApp or GPX)
paraules: share, send, export, gpx, download, pass on the route, whatsapp, share route, compartir, exportar, fita file, json, move to phone, move to computer, another phone
porta: marca:m-comp
With the route open, tap **⋯** on the card at the bottom → **Share** (on a computer, the card at the top), and choose:
- **Message for clients (WhatsApp)**: a message with the day, meeting and start time, meeting point, a reminder to arrive early because the car park fills up, a simple forecast, footwear and clothing, water, food and the links to the sheet and the track (if you have already uploaded them from **Sheets**).
- **GPX track**: choose what to share. **Plan A** (for the GPS watch: Garmin, COROS, Suunto, Polar…), with the plan B junctions as waypoints; **a single plan B or A+**; or **all plans together**, one track per plan, for Land, Wikiloc or OsmAnd. Watches and COROS merge all the tracks in a file into one (and draw straight lines between them): to follow it, share a single plan.
- **Whole route, to open in Fita**: a `.fita.json` file to move the route from the phone to the computer or the other way round, with no account or cloud. Everything goes with it: timings, stops, plan Bs, tricky passages, talking points, notes and sheet.

**Opening it on the other device**: send yourself the file (WhatsApp, Drive, email…). On Android, tap it and choose **Fita**. On iPhone and the web, **Routes → + New route → Open a Fita file**. In the Windows program, **File → Open a route or a GPX…** or drag it onto the window; the file made by **File → Save** also opens on the phone. If you already have that route, Fita asks whether to replace it.

## Working without signal
paraules: no signal, offline, no internet, no connection, download maps, save maps, offline maps, sin cobertura, sense cobertura
porta: conf:mem-sec
Routes are saved on the phone. The maps and paths you have looked at are also kept, and in **Settings → Phone storage** you can see how much each thing takes up. To be safe, download the maps of the route before you leave.
- **Download them**: in **My routes**, tap **Download maps** under the route (or, with the route open, **Maps and layers → Download maps**). This includes plan A, **plans B and A+** and the terrain.
- **They stay with the route**: you can close it and, when you open it again, the maps are there, even without a connection. The list shows **Maps saved** and how much space they take.
- **If some are missing**: when you change the route or the base map, the app tells you and you complete them with one tap.
- **When you delete the route**, its maps are deleted too, except the parts used by another route.
- Maps are saved on this device: on another phone or computer you have to download them again.

## Save routes to the cloud
paraules: github, cloud, sync, synchronise, copy, backup, upload routes, token, share with partner, repository, nube, núvol, sincronizar, correu, codi, pla de pagament, gratuït, email, code, plan
porta: conf:g-sec
In **Settings → ☁️ Cloud** you sign in with your email: you get a 6-digit code and you're in, no passwords. Then, in **My routes**, the **☁️ Upload to the cloud** button saves the route and you have it on any phone or computer where you sign in with the same email.
- **Free plan**: up to 2 routes in the cloud.
- **Paid plan**: unlimited routes and the tracks (GPX) uploaded to the cloud, linked to the sheets for clients. It is activated with a code in **Settings → ☁️ Cloud → Switch to the paid plan**.
- **Sign out of the cloud** ends the session on that device; routes stay on the phone and in the cloud.
The Fita team can use GitHub under **Advanced · GitHub** (token only inside the app; don't send it by chat or email).

## Fita on the computer (Windows)
paraules: computer, windows, pc, program, desktop, big screen, laptop, install on pc, ordinador, ordenador
porta: marca:ft-nav
On a computer, Fita looks different: a button bar on the left, the route panel always open beside it and the map filling the rest of the screen. This happens on the web when the window is wide enough and also in the **Fita for Windows** program, installed from GitHub *Releases* with the `Fita-…-Windows.exe` file (Windows warns the first time: «More info» → «Run anyway»).
In the Windows program, the **File** menu has **Save** (Ctrl+S: the route to the routes folder and its GPX files to the tracks folder), **Save as…** (you choose where), **Open a route or a GPX…** (Ctrl+O) and options to choose both folders (by default Documents\Fita\Rutes and Documents\Fita\Tracks). You can drag a GPX onto the window to open it. Shortcuts: **Ctrl+O** open a GPX, **Ctrl+F** search for a place, **Ctrl+1** map, **Ctrl+2** routes, **Ctrl+3** weather, **Ctrl+4** sheets, **Ctrl+5** settings. On the computer there is no Navigate button: navigation is for the phone. You can also change them in **Settings → Folders**. **Esc** exits full screen.

**Hide the panel**: the **◀** tab on the edge of the route panel (or **Ctrl+B**, or View → Hide or show the panel) hides it and the map fills the screen; **▶** brings it back.
## What's new
paraules: what's new, version, changes, update, changelog, news, novedades, novetats
porta:
- **1.42**: in **Talking points**, **Identify with a photo**: plants, birds, insects, mushrooms… Free, no key, and it works without signal too.
- **1.42**: the **Fita Map** has many more names: **farmhouses, chapels, castles, caves, springs and local places**. Tap one to see what it is and how to get there. You can turn them off in **Maps and layers → Terrain names**.
- **1.42**: the main map shows the **full names of the points**, as when navigating, without overlapping. You can turn them off in **Maps and layers → Point names**.
- **1.42**: when creating waypoints, you choose whether you want **junctions** or not, and you can remove them all at once. Repeated names get a letter (Junction-a, Junction-b…).
- **1.42**: in the editor, **Draw → Visit a place**: tap a chapel, a peak or a spring off the route and the app adds the way there and back along the paths.
- **1.42**: **Routes here**: the signposted routes of the area (GR, PR, MTB, greenways…), on the same map. Choose one, see it whole and **make it yours**.
- **1.42**: you choose whether you want **waypoints, plans B, both or nothing**, when you save a route or later in **⋯ → Automatic points and plans**.
- **1.42**: in **Weather**, the buttons for the plans B and **Change day or time** now take you straight there.
- **1.42**: **sheets with a weak signal**: they no longer keep waiting; they come out with what is there, say what may be missing and use the saved maps.
- **1.42**: **panels follow your finger**: drag them up to open and down to close (route, navigation, editor, Safety, “On foot”, Maps and layers, More…).
- **1.42**: **alerts on the way** in **On foot**, **By bike** and **By car**: unpaved sections, fords, tunnels, fast roads, steep slopes and where to get off your bike, in red and with a triangle you can tap.
- **1.42**: a very long way (**On foot**, **By bike** or **By car**) is worked out **in full, end to end**, and always gets as close to the place as the paths on the map allow. And very close up, roads, paths, rivers and contour lines have **real curves**: roundabouts are round.
- **1.42**: in **Talking points**, look up by name a species you've seen and Fita adds the photo and the explanation. It can go in one place or the whole route.
- **1.42**: **cycle routes on the map** (EuroVelo, greenways, MTB…), with their code and name, and **By bike** to get to any place.
- **1.42**: when several routes share the same path, **you see all the colours**, side by side, and very close up **the names along the path**.
- **1.42**: by bike, the route **never goes over cliffs, gullies or paths that are too steep**: it starts at the nearest place you can ride from, and stretches where you need to get off are marked on the map. Plan Bs and alerts designed for cycling.
- **1.42**: **more accurate ascent**: before, it was counted too low, especially on routes with lots of ups and downs. On your routes, tap **Recalculate**.
- **1.42**: **bike routes**: touring, MTB and road, each with its own paths and pace.
- **1.41**: in the editor, **Move**: the points of the route appear and you drag them with your finger wherever you like.
- **1.41**: **much more accurate elevations**: Fita now uses official laser-scanned terrain. Contour lines every 10 m with more detail, and a more reliable profile, ascent, times and slopes. Update the routes you already had with **Recalculate**.
- **1.41**: the **radar** loads much faster and the animation no longer stalls or shows blank squares; when you move the map, the rain always moves with it.
- **1.41**: while navigating, the Weather **radar** no longer traps you: one finger scrolls the panel, and two move and zoom the map.
- **1.41**: while navigating, **Weather** marks **where you are**, between which two points, and shows the **next point** in green with the weather you'll find there. It opens right at that spot.
- **1.41**: if you add or move a route point, or change its code, the **weather for the points** is requested again automatically, so none is left without a forecast.
- **1.41**: by car, **roundabouts** are only ever taken in the right direction. For some of them the map doesn't say they're one-way, and Fita could send you round the wrong way.
- **1.41**: new **Weather → Summary**: a sentence tells you whether the weather fits your schedule, you see the weather **where you'll be each hour**, all day long, and what to keep in mind, and you can send a **message to the group** with the forecast and what to bring.
- **1.41**: move the **rain radar** with one finger and zoom with two. It now has a **key** for rain and snow, buttons to jump to the route, the region or the whole world, and a smoother animation.
- **1.41**: at **roundabouts**, navigation now says the **exit number**.
- **1.41**: by car, **roundabouts** you go straight through no longer say “turn left”, and the route line no longer covers **road names and numbers**.
- **1.41**: in the editor, **waypoint names** now change and save properly (before, you had to tap twice and they were sometimes lost), and **Number in order** is now a proper button at the top of the list.
- **1.41**: new **Weather** section, shorter and tidier, with four tabs (Summary, Points, Radar and Snow) and its own weather icons. The snow line warning only appears if it is near the route, and official warnings show in the summary.
- **1.41**: the **heatmap** also shows in **3D**, over the terrain.
- **1.41**: in **Briefing and talking points** and **Safety**, tapping the map collapses the panel and another tap opens it again. To add a talking point, tap **New**.
- **1.41**: in **Weather**, **Snow on the ground in the area**: the depth given by the area's avalanche bulletin and the centimetres nearby stations are measuring now (Catalonia, Switzerland and the United States).
- **1.41**: the **outing report** starts with a map of the path you took, taken from the recorded activity.
- **1.41**: **outing report**: planned and actual time at each point, time for each leg, stops, pace, safety margin, heart rate and what to improve next time. It is saved, can be compared and comes as a PDF.
- **1.41**: after “End of the route”, Fita no longer warns that you are off route or going the wrong way.
- **1.41**: more reliable **voice alerts** with the screen off: the phrases for the route are recorded on the phone when you start, and if the voice fails it tries again and notes it in the log.
- **1.41**: **coverage for emergencies** now works all over the world, with the same button as always, and also appears in SOS and in the guide's sheet outside Catalonia.
- **1.41**: long routes **show up right away**, even on a poor connection: first the approximate route, which is refined while you look at it.
- **1.41**: when going to a place, **ferries are shown on the map** and the card says which ones they are: ports, line, operators and duration.
- **1.41**: **maps stay with the route**: the list shows which routes have them and how much space they take, the download includes plans B and A+, the app tells you if some are missing and, when you delete the route, they are deleted.
- **1.41**: **navigation view** to reach a place, on foot or by car: a tilted map that turns with you, the next turn with its street name, voice directions and arrival time. Zooming no longer stops following you, and the card can be folded.
- **1.41**: **On foot** and **By car**: tap a place on the map, or press and hold, and Fita guides you there: way, distance, time and a notice on arrival. Switch between on foot and by car, or change the start, without looking for the place again.
- **1.41**: **places and services** on the Fita Map: restaurants, toilets, car parks, supermarkets, petrol stations, pharmacies… Tap an icon for opening hours, phone and directions. Hide them in **Maps and layers**.
- **1.41**: the **Fita Map** is **much smoother**: the graphics card draws it now. Zooming is continuous, names are never stretched or shrunk and, while the detail arrives, you already see the wider map. In the editor and while navigating too.
- **1.41**: in the editor, the path it finds follows **waymarked trails** (GR, PR, SL) even if there is an unmarked path that is a little shorter.
- **1.41**: **options** in the editor: when you draw a stretch, other possible ways appear with their time, km and ascent. Tap one to choose it or save it as a **plan B**. Also for stretches already drawn, in **Redraw**.
- **1.41**: full **avalanche bulletin for Switzerland**: distribution, problems with size and release type, snowpack and trend, with the text translated.
- **1.41**: if a country changes its avalanche bulletin or doesn't respond, the app says so and opens the official one. And the bulletin says **until when it is valid**.
- **1.41**: **coordinates of any point**: press and hold on the map to get its UTM, worldwide; tap it to copy it.
- **1.41**: in **SOS** and in the guide sheet, the UTM now uses the zone and band of the place you are in (32V in Norway). Until now SOS always worked it out with 31T, which is only right for Catalonia and nearby.
- **1.41**: the **Fita map** now shows road kilometre markers (km 8), also offline. In **Spain** and **France** they are the official ones (IGN), on almost every road; in the rest of the world they come from OpenStreetMap, and some places have few or none.
- **1.41**: the **Fita map** now shows the numbers of motorways and roads (C-16, N-260, GI-521…), in 2D, in the editor and in 3D.
- **1.41**: if you change the date of one day of a trek, the following days move with it (in the editor and in the route list).
- **1.41**: in **Schedule**, the row of days in the **Trek summary** no longer jumps back to the start while you swipe it.
- **1.41**: avalanches in the **United States**: the danger level for the area your route crosses and a link to its bulletin (in Colorado, opened at the exact point).
- **1.41**: the **avalanche bulletin** now shows in every country of the European service (Norway, Sweden, Finland, Scotland, Iceland, Slovenia, Slovakia, Poland, Romania…), with the name of the area. And its drawing works again outside Catalonia.
- **1.41**: when you save a route to the cloud or to a file, everything Fita has found in **Safety** and **Talking points** goes with it, even what you have not picked: no need to search again on the other device.
- **1.41**: trails without a code now show their **name** (the Lycian Way in Turkey: “Likya Yolu”), **long-distance trails** in other countries have their own colour, and the trail layer covers many more countries. The map is smoother: it always glides when you let go, every turn of the wheel counts and zooming out no longer leaves it blank.
- **1.41**: the map is much faster (it is drawn separately and the app does not freeze), **tracks** and **footpaths** now look different, and “Maps and layers” offers the maps of the place you are viewing again.
- **1.41**: **Fita map**, our own base map: the same all over the world, clean, with relief and contour lines, and you can save it to use without coverage.
- **1.41**: cleaner **map**: the same all over the world, and you change it when you like; zoom out to see the whole world; paths no longer cover the names; they appear in order (motorways, roads, GR and PR, tracks and footpaths), and the map keeps gliding when you let go.
- **1.41**: **very long** routes, with no limit: Fita offers to split stages over 60 km into days, multi-day routes use far less memory and data, and you can tap **Cancel** while a route is being created.
- **1.41**: new **paths**: they show from the whole of Europe down to the footpath, each zoom with its own detail, they fade in with no blank patches, and GR, PR and SL trails are a continuous line. In the editor and in 3D too.
- **1.40**: **going the opposite way?** If you start a loop from the end or turn back, Fita notices, warns you and, if you like, guides you in that direction. And a **pause** button while navigating: it turns off the GPS to save battery. The **2D map** can now also be rotated and tilted with **two fingers**, and while navigating it looks like a car sat nav, with more of the path ahead. And **nothing is counted** until you start the route and you are on it, and the clock stops when you finish. It warns you sooner if you leave the path: at **30 m**. In the explanations, **plants and wildlife** are the ones really found there: in a city you no longer get animals from the mountain next door.
- **1.39**: **plants and wildlife on the map**: species someone has seen right by the trail appear where they are, with the talking point and the photo.
- **1.38**: **talking points** are now complete and have photos on the computer too (before, if a source said we were asking too much at once, many were missing); the search now waits and, if a source doesn't give everything, it tells you. The whole app has been reviewed in Spanish, English, French and Italian, including the Windows menus, phone notifications, winds and sheets.
- **1.37**: all **talking points in your language**: those from a source in another language are translated automatically, and you can view the original. **Adding and removing** a talking point takes one tap, and it is not deleted. The **All** list scrolls from anywhere and folds with the small bar at the top.
- **1.36**: much fuller **talking points**: the history and description of each place, and how to recognise each plant and animal, with a **photo** (also without coverage); the panel **collapses** to show the whole map, and well-known peaks nearby are included too. More sources: iNaturalist, Barcelona Provincial Council and IGME. Press **Find points of interest** again on routes you already had.
- **1.35**: **move routes between phone and computer** with a file: **Share → Whole route, to open in Fita**. The file and the **cloud** now also carry the start time, pace, stops and reviewed tricky passages.
- **1.34**: **waypoints**: the code and name you set in the editor are now the same ones you see on the map and everywhere else, and the **code no longer disappears** when you change the name. If you use a code that already appears further on, the following ones move up one number. New: **Number in order**.
- **1.33**: on the main map, if you move the map to look at the route, **it no longer jumps back to where you are**. In **Settings → Controls** you choose whether it goes back only while navigating, always or never.
- **1.32**: **Find points of interest** no longer finds fewer the second time: the ones you had discarded or deleted come back, and what was already found is kept. **Languages**: plan B alerts are now complete in Spanish, English, French and Italian, and place names are no longer translated.
- **1.31**: **Plants** in “Find points of interest”: it now finds the trees, shrubs and flowers of your route anywhere in the world, high mountains included. Trees and shrubs seen right by the trail appear on the map, and it marks where you go from the sunny side to the shady side.
- **1.30**: in the **editor**, only the plan you are editing is coloured; the others are grey, with their name; you can also add **waypoints to plans B and A+**, each with its time. **Maps and layers**, without repeated lists. New logo. New: **Your maps**, to open your own MBTiles or PMTiles maps, including OpenStreetMap. The two **opacity** sliders are now in plain view in **Maps and layers**; “More options” is gone. Tap a **hazard triangle** on the map to see right there what the danger is. **3D on a computer**: arrows to rotate and tilt the map. ICGC **Avalanche zones** layer on the main map, in the editor and in 3D. **Safety with a map**: the hazards the app finds are numbered on the map (2D and 3D) and you review them one at a time; only the ones you accept go to the main map, the briefing and the guide sheet. In the **editor**, a new **Hazard** tool to add your own. **Guide sheet**: the tricky sections annex is now a map with numbered hazards and, below it, the list in the same order; tracks download from a short link and there is no longer a nearly empty page. **Guided tour**: shows where the Summary and Schedule are even if the panel is hidden, and Safety too. The route card now folds away when you drag it down slowly too. **Sections table**: tap a point and the map goes there; it is marked on the map, on the profile and in the table. **Briefing and talking points**, a new screen: tap the map to place what you will explain (geology, wildlife, plants, heritage, landscape) and find points of interest along the route, worldwide and from several sources; what you add goes to the map, navigation and the guide sheet.
- **1.29**: in **3D**, names of peaks, passes, huts and villages stand upright on the terrain, and route point names are always readable. While navigating, the weather at each point is larger and, if the next point is off screen, the next three appear at the bottom. **Avalanches**: if there is no bulletin for the day of the outing, the closest one is shown with a clear notice.
- **1.28**: **New editor**, with the same clean screen: a card with the figures, the plans and four tools (Draw, Redraw, Delete and Waypoint), and the rest under **⋯**. **+** on the map to draw a route at the place you are looking at. The editor and the map now count elevation and time the same way. **Cleaner screen**: with a route open, a single card at the bottom (profile, plans and Navigate) that you pull up for schedule, weather, snow and sheets, and only three buttons on the right. New **Maps and layers**, with a sample of each map. **Slopes** by bands (30, 35, 40 and 45°) and **route coloured by steepness**, also in 3D. **SOS** while navigating too. New icons. The card folds by itself when you touch the map. While navigating, the **compass** on the right instead of the “Follow me” button.
- **1.28**: **3D map**: tap **3D** on the right of the map and the same map is laid over the terrain, with or without a route. You can search, change layers, tap plans A, B and A+ and **navigate**: the map follows you and turns with you. Also offline, with downloaded maps.
- **1.27**: on the avalanche map, on a multi-day trek, you can pick the day (Day 1, Day 2…) to see whether each day's route crosses avalanche terrain.
- **1.26**: **🥾 Paths and difficulty** in the schedule: SAC grade of each section, waymarked trails and a warning about unmarked paths (also in the route sheets); option to adjust time by difficulty. In Weather along your way, the freezing level and snow depth at each point. In the editor, if «the gentlest» takes too long a detour, the shortest path is used and you are told.
- **1.25**: the route rose in the avalanche bulletin is shown small inside the map (tap it to enlarge it). The watch texts no longer refer only to COROS: they apply to Garmin, COROS, Suunto, Polar…
- **1.24**: in the **More** menu, **Settings** is next to Activities; where a plan B runs along plan A's path, tap twice to pick the plan B.
- **1.23**: the map no longer cuts off at the edges (you can go round the world); with no route, the map opens showing the whole Iberian Peninsula; the map scale also works when zoomed out. After going round the world, each area's map is picked correctly.
- **1.22**: the map no longer goes blank outside the area of the chosen map (e.g. ICGC at Aneto): the recommended map for that area is used automatically; Catalonia, Andorra, Aragon and Roussillon are told apart better at the borders.
- **1.21**: splitting into days is easier: **Days** box in the editor with one card per day, **Suggest** (splits the route into the number of days you choose, with similar hours and looking for huts) and **tents** on the map that you can drag, name or remove. In **Schedule**, a **Trek summary** with each day's times; days are picked below the route card and today's day is picked automatically. On the map, the walked section turns grey; tap another day's line to pick it; **Remove day** shortens a trek and **Join** merges days. In the editor, the **Colour** button changes the colour of the plan you are editing (plan A, plan Bs, A+s or the day).
- **1.20**: the Claude features use **Sonnet 5.6** and **Opus 5.6** (anyone on version 5.5 moves automatically), with more accurate web search. If the reply is cut off or a point is missing, the app now tells you. In the **cloud**, very large routes and tracks now download in full.
- **1.19**: **I do the whole route and arrive on time** always works out the pace needed to arrive at the time set (before, if you didn't change the arrival time, it used the hiking pace or yours); it warns if the time isn't possible. The average pace needed is shown in the option itself and on the route card.
- **1.18**: the editor is much smoother when dragging the map with many paths and trails loaded.
- **1.17**: when connecting waypoints automatically, the last one is connected too even if it's where the route starts (loop routes); if the route doesn't return to the start, the **↩️ Back to the start** button closes it.
- **1.15**: Fita appears in the phone's **Open with…** and **Share** for GPX, WPT and KML files; on Android, **📍 Load waypoints** now lets you pick .wpt files.
- **1.14**: in the editor, change the **code** of waypoints (P1, P4c…); on the computer, **hide the route panel** (◀ or Ctrl+B) and the waypoint list is no longer cut off.
- **1.14**: WPT files from TwoNav/CompeGPS and OziExplorer (UTM too) in **📍 Load waypoints**; on the computer, also with File → Open.
- **1.13**: **load waypoints** (GPX or KML) to create a route: connect them automatically or by hand; on the computer, by dragging the file onto the map; the ones not on the route stay as points of interest.
- **1.13**: tap a plan on the map to see its summary (highlighted); when navigating, a question at each plan B junction and a **🔀 Plan A ▾** button to switch plans; the limit and plan B strip above the tabs is gone.
- **1.12**: the profile on the map stays put above the panel; opening the panel covers it.
- **1.11**: the client sheet uploads the track to the Fita cloud (paid plan) so the PDF's «Download the track» link works, and the notices no longer mention the GitHub token.
- **1.9**: the elevation profile is now only on the map (also when navigating), with a colour legend; the Profile tab is gone. In the cloud, **☁️ Upload all routes on this device**.
- **1.7**: **elevation profile on the map** (⋯ → ⛰️ Profile), semi-transparent, coloured by shady and sunny side, % gradient or a single colour; on the computer, **Esc** exits full screen and **Settings → Folders**.
- **1.7**: **☁️ Cloud** for clients: sign in with email and a code, 2 routes on the free plan and unlimited routes and tracks for the sheets on the paid plan.
- **1.7**: better plan Bs: shortcuts that skip a loop or a summit and rejoin plan A; huts and road exits only if you get there clearly sooner than to the end, and downhill; more realistic elevation gain when correcting heights with the terrain model.
- **1.7**: **Fast-track** now looks for the shortest path by default (the quickest, preferring waymarked trails); under «Which path it looks for» you can choose the gentlest.
- **1.7**: a single **+ New route** button (draw, load a GPX or open a route); tapping the route card: edit, share, sheets, change or close the route; the **day's summary** (arrival, time limit, margin and plan Bs) always in view; short tabs (Summary, Schedule, Plan Bs, Layers); in **My routes**, tapping a route opens it and the rest goes under ⋯.
- **1.7**: a layout of its own for the computer (bar on the left, fixed route panel and big map), drag a GPX to open it, keyboard shortcuts and the **Fita for Windows** program.
- **1.7**: fewer duplicates: the **More** menu in three groups (Prepare the outing, During the outing and Settings), 112 only on the **SOS** button, a single **Save** in the editor, «cloud» instead of «repository», **My profile** for the sheets, notices that don't cover the buttons and much faster paths on the map.
- **1.6**: «Share → GPX track» lets you choose the plan: plan A for the watch, each plan B on its own or all together.
- **1.3**: fewer map buttons: **⋯ More** groups Show paths, Share and, in navigation, Names and Weather; **Route** and **Where I am** are one button that switches between the whole route and where you are.
- **1.2**: in navigation, the ⛅ Weather button shows on the map the weather for the points ahead (icon, temperature, arrival time at the current pace and mean/gust wind; if none are in view, a strip at the bottom with the next three); in Weather on the route, the selected point is always marked.
- **1.5**: for Catalan sectors, the ICGC avalanche bulletin with its own icons (in the app) and the official BPA pages (in the guide's sheet); fronts map for the day of the outing; the avalanche bulletin looks like the official BPA (level, primary and secondary situation, distribution by aspect and altitude, size, natural or human-triggered origin and tendency), in the app and in the guide's sheet; the sheet adds the Meteocat warnings map (Catalonia) or Windy's (elsewhere).
- **1.4**: the guide's technical sheet comes out as a multi-page PDF (plan A, plan B maps and cards, A+, plan C, weather, coverage, avalanches and annexes, with the tracks attached; styled like a hand-made sheet, with kit by category); «Share» sends a WhatsApp message for clients (meeting, weather, clothing, water, food, parking and links) or the track; automatic points say «Before the climb» and are added at complex junctions.
- **1.2**: in Weather → Snow and avalanches, the bulletin's avalanche problems (main and secondary, aspects and elevation), the trend and the last 7 days; in the hourly wind, the gust is separated with «/» (9/67).
- **1.1**: paths load and draw much faster; the first time the app opens you choose the language and a sample route is loaded; guided tour (including distance, time, elevation and planning) and help in **Settings → Help** («Ask Fita»), in all five languages.
- **1.0**: first version of Fita in the team cloud.
