# Changelog

## 2.16.0

- Autosave of a large sheet no longer stringifies every polygon into localStorage. The browser keeps a small peek there and the full world in IndexedDB, so a continental map does not freeze the tab on the first save.
- Realm lines are counted in one pass and reused until the map changes, instead of scanning every cell once per kingdom on each inspect.
- Brush and hit buckets use packed numeric keys. Mesh duals test neighbor links with a set built once, so polygon rebuild does not scan neighbor lists by hand. Neither change alters a seed's geography.

## 2.15.0

- 过路 and 行程 sit in collapsed details, the same way 编辑格子 does. Create and diplomacy stay gated. 简报 copies the realm and river lines for the table.
- Rivers are stroked along the thalweg instead of a quadratic that bows off the channel. Coast and border lines remember their boxes so a pan does not remeasure every vertex.
- The hit index stores each cell once and searches the neighboring buckets at click time, so a continental mesh does not triplicate the grid.

## 2.14.0

- Map controls: the overflow list no longer stays open over the map. 「更多」 names the active extra tool and closes after a pick. Pan no longer keeps a hint card on the canvas. River no longer shows a unused brush slider.
- Pan is drag, Space, middle-click, or right-click. Shift is only for 建城 (city) and 连路 (sea lane). Dragging to pan no longer jumps the inspector; a click still inspects.
- Escape closes menus, cancels measure or a journey draft, then returns to pan. H hides both side panels and the map chrome. On a narrow window, folding a panel actually removes it from the layout, and 「界面」 sits above the bottom dock so it is still reachable.
- Switching tools drops an unfinished road, river, or journey. Version query on CSS/JS is 2.14.0.

## 2.13.0

- Settlement names follow the site and the rank: a harbor culture says 港 or haven, a ford says 渡 or ford, a highland burg says 堡 or burg, and capitals inland say 都 or stad. This is still the culture's phonology, not a language simulator.
- The inspector, the realm roster, and search share one gazetteer line: capital, town count, land cells, culture, faith, and wars. It is computed when you look, so it is not a second copy in the save.
- After the rain-weighted rivers exist, a shallow thalweg cut lowers the channel without letting a later pass drain it to the sea. Wet rivers cut more than dry ones. Applying wind still does not change height.

## 2.12.0

- Convergent belts stay chains: strain blurs only along the plate margin, so fine grids no longer fatten ranges into blobs. Border cells are no longer forced underwater, so a continent can meet the map edge.
- Meanders are clamped onto downhill river cells. River cuts follow each basin's climate, so arid maps stay thinner than wet ones. Mountain marks use prominence and slope, and lakes of 2–6 cells are dropped.
- Optional 南北双半球 (off by default) puts cold on both map edges. The coast moisture floor no longer erases subtropical west-coast deserts, and the orographic peak term no longer outrains the windward foot. 应用风向 restamps climate and river width from the existing channels without touching height.
- Cities and towns are ranked by settlement score. River and lake names take a hydronym from the local culture (河 / 江 / River) instead of a bare syllable plus 湖.
- Chrome: compass and scale sit off the status strip; status, save state, and zoom share one bottom bar, and on a narrow window that bar and the tool rail are a single dock. 「界面」 hides the map chrome. The masthead keeps 图名 / 种子 / 生成 on one row; 复制 / 链接 / 范例 / 帮助 sit on the next. After a world exists, ① 生成 stays collapsed. The first run is only the welcome dialog. Tool hints show in the option card, Escape closes 图层, and errors stay on the map until dismissed. Inspector create and diplomacy wait until they apply, and 编辑格子 stays collapsed.

## 2.11.0

- Lakes are enclosed water below sea level, not leftover depression fill. Named lake features flood separately from continents, so inland water gets its own name. Tributary rivers stop at a confluence instead of redrawing the trunk to the mouth.
- Culture type follows the hearth (coast, river, highland, desert). Ocean is impassable, with extra hearths on large islands that would otherwise stay blank. Towns score higher at confluences and river mouths; capitals pick from that ranking.
- Continentality scales with cell size so a fine mesh is not instantly inland. Windward slopes pick up orographic rain. Roads no longer hug every river cell. Province and faith colors are hex, so the inspector picker works.
- Tool options sit beside the active rail button. Hover names only towns and markers; the status bar keeps the rest. Cell-layer edits fold under 编辑格子. 立国 only appears on a town. The status strip no longer covers the zoom hud.

## 2.10.0

- The shell follows one charter: generate → view → edit → inspect. The header keeps name, seed, and generate. The left panel is two numbered steps (generate and save). Map tools sit on a six-button rail; stamp, river, road, marker, move, rename, measure, and journey sit behind 更多. Tool options appear in a card next to the active tool. Style and layer toggles live only on the map. Roster kinds are a single select.
- Duplicate chrome is gone: no edit step in the sidebar, no second layer list, no header panel-fold buttons, and the on-map style dock is a select plus a layer popover instead of two rows of chips.
- The inspector groups geography and society and skips empty rows. Search results stay hidden until you type. Generate folds wind, plates, sea, recipe, and reroll under 高级.

## 2.9.0

- The basemap no longer draws a hex grid as you zoom in. Cell edges appear only when that toggle is on. Neighboring cells are stroked in their own fill so the gaps between them close, and the baked sheet does the same.
- Coastlines and realm borders are smoothed a second time. Roads take one more corner-cutting pass. Street, chart, and survey sheets use a sans and a dashed boundary, and they leave the mountain ticks off the paint.

## 2.8.0

- Four paint styles: street map (OpenStreetMap-like land, woods, fields, and town blocks), nautical chart, survey sheet, and dusk. Street-map roads use motorway, primary, and local casings. Blocks appear when you zoom in.
- Fine coastlines gain a midpoint pass after the ocean is known. Inland cells stay six-sided. Simplex sampling no longer allocates a closure per octave, and depression fill uses a typed heap.
- The cell cap is 360k. A continental sheet can be generated at cell size 4, and the detail menu adds an extra-fine step.

## 2.7.0

- The fit view is a light reference basemap: paper-colored land, flat blue water, cased trunk and primary roads, and city dots with haloed names. Trails and villages wait until you zoom in.
- Roads are planned on a coarse land graph, then refined along the cell mesh with one reused search buffer, so a denser settlement layer does not search the whole grid once per road.
- The overview bitmap fills once per color, with hillshade in a few shade buckets, instead of one canvas call per cell.

## 2.6.1

- The same style and view choices sit on the map itself, above the canvas, and stay in step with the sidebar.

## 2.6.0

- Style presets now include satellite, bathymetry, tectonic plates, copperplate, runoff, drainage basins, and latitude climate belts. Each one only recolors cells; the mesh, rivers, and society stay as they are.
- View toggles for hillshade, elevation contours, a screen vignette, and cell edges. Hillshade is baked into the overview bitmap. Contours are chained from elevation crossings and drawn only while the toggle is on. Cell edges appear when the cells in view stay sparse.

## 2.5.1

- Terrain adds subduction trenches, foreland basins, and a few intraplate hotspots. Land heights follow a hypsometric curve (broad lowlands, a short high tail). Cold highlands take one capped glacial carve.
- The README now has a full English guide beside the Chinese one, including the continental default sheet.

## 2.5.0

- Default atlas is the continental sheet at fine spacing (3840×2400, cell size 5), with a 200k cell budget. Fine meshes subdivide coast polygons.
- Surface wind follows a three-cell circulation (trades, westerlies, polar easterlies). The wind control is a bias on that field. Rain shadows walk upwind along the local wind.
- Fluvial wear uses a capped stream-power law and leaves the lowest coastal cells alone. Low-gradient rivers meander. Each land cell records a drainage basin, and the inspector names the watershed.

## 2.4.1

- River moisture is applied after the channels exist, so a dry-belt river still freshens its banks before biomes are chosen. A province id is dropped when a height edit moves that cell into another realm.
- Roads that now cross ocean, and sea lanes that now cross inland, are pruned. The examples list is filled when the workshop opens, and an edited landform recipe is written into the autosave.
- Raise and lower no longer rerun the full hydrology pass on every brush tick. Zoomed-in drawing walks only the cells in view, and the population layer caches hinterland pressure until towns move.
- The header actions wrap, so 范例 and 帮助 stay reachable when the window is narrower than the full toolbar.

## 2.4.0

- Climate follows latitude bands (wet equator, dry subtropics, storm track, dry pole) plus distance from the sea. Coasts stay milder; interiors have a wider seasonal range, which also nudges where towns prefer to sit.
- One slope-slump pass, then rivers are redrawn from precipitation. Width and Strahler order come from the mouth, so a trunk reads wider than its sources. The upwind walk stays capped, and wind-only restamps still leave the river network alone.

## 2.3.0

- Campaign journeys: click waypoints and the workshop pathfinds a march that prefers roads, or a sea lane when the coast-to-coast chronicle is faster. Enter (or 封存行程) stores days, leagues, and stops (towns, fords, biomes) on the save. The roster, search, inspector, and map draw them; Backspace drops the last stop.
- Raise, lower, and paint brushes query a cached spatial grid instead of scanning every cell on each stroke.

## 2.2.0

- Generators no longer re-export data catalogs or JSON helpers. Diplomacy labels/ties, biome ids, and landform recipes are imported from `data/` (tests included).
- Unused `MapGenerator.rebuildRoutes` is gone; the worker still uses `rebuildRoutesAndMarkers`.
- App event wiring is `src/ui/bindings.js`. River carve and stamp recompute go through `EditorContext` (`carveRiver`, `recomputeNow`) instead of App special-casing those tools. Marker place/erase and moving a town live in `editors/markers.js` and `editors/settlements.js`.

## 2.1.0

- Editor mutations left the generator layer: founding/deleting towns is `src/editors/settlements.js`; drawing an extra road is `src/editors/routes.js`; `pruneRoutes` / `removeRoutesThrough` are `src/data/routes.js`.
- Landform recipe JSON lives in `src/data/landforms.js`. App overlays steps only through `MapGenerator.applyLandformSteps` and no longer imports `landforms.js`, `rng.js`, or `civilization.js`.
- Stage labels, style ids, and map extents live in catalogs. Undo is `src/ui/history.js`; loading chrome is `src/ui/jobChrome.js`. Architecture tests require App to import only `MapGenerator` from generators.

## 2.0.0

- Architecture: landform / stance / route / recipe-step labels live in `src/data/catalogs.js`. Diplomacy JSON helpers (`tiesFor`, `setStance`, `pruneDiplomacy`) live in `src/data/diplomacy.js`. Generators keep only placement algorithms and re-export for existing tests.
- `src/ui/format.js` imports `data/` only — no generators. Dialogs, inspect chrome, and the landform recipe list are `src/ui/dialogs.js`, `inspectPanel.js`, and `recipePanel.js`. Canvas HUD (compass, scale, grid, measure, draft, highlight) is `src/renderers/hud.js`.
- Architecture tests now fail if any UI helper besides `app.js` / `generateClient.js` imports `generators/`.

## 1.9.0

- First visit opens a welcome instead of generating a huge map: quick start (medium-coarse), examples, or generate with the current settings. Empty canvas has the same shortcuts.
- Generation, rerolls, wind, and recipe-apply can be cancelled (Esc or the overlay button). Jobs no longer stack.
- Replacing a world (generate / example) always confirms. Overwriting a slot confirms. Confirm buttons use the action’s own label.
- Autosave reports failure instead of claiming success. Ctrl+S flushes autosave; Shift+Ctrl+S exports JSON. Drop a `.json` file onto the window to import.
- GitHub Actions Pages publish now includes `icon.svg` and the web app manifest. `file://` shows a banner; noscript and a skip link are present.

## 1.8.0

- Inspector and roster HTML live in `src/ui/format.js`; tool hints are the single Chinese source on each tool class.
- Create a culture or faith on land, or found a realm on a town, then paint to expand. Recolor any named entity that has a color.
- Inspector lists roads through a cell and can delete one route; roster has a 商路 tab.
- **应用风向** restamps climate and biomes only. Height recompute keeps hand-drawn routes, markers, river names, diplomacy, and culture/faith/province paint.
- Worker op `climate`. Tests glob `src`. Manifest icon is `icon.svg`.

## 1.7.0

- Architecture: one catalog for biome / marker / culture / faith / feature labels; the canvas renderer no longer imports generator modules.
- Generation reports climate as its own stage. Recipe-apply and name reroll run in the worker. Dead `addBurg` / `removeBurg` shortcuts (which rebuilt the whole road net) are gone — editors own those mutations.
- Contracts in `types.js` match the real MapGenerator, editor context, and renderer APIs. Persistence docs describe IndexedDB as primary.

## 1.6.0

- Every generated layer is editable: paint biome / culture / faith / realm / province, and change them in the inspector.
- Entity names (including rivers and features) and neighbor diplomacy stances can be rewritten without a reroll.
- Landform recipes can be applied onto the current heightmap; autosave state is visible on the map.
- Erase can drop a road without regenerating the rest of the network. Empty paint pigment samples a cell (eyedrop) and does not push undo until a stroke actually paints.

## 1.5.0

- Campaign workshop: click-to-stamp hills / pits / ranges, click two towns to draw a road or sea lane, population hinterland layer.
- PNG export is a folio plate (title, seed, legend) rather than a bare canvas.
- Example worlds in the header so a first visit can open a finished-looking atlas.
- Rename tool no longer throws when clicking a settlement (`s` was undeclared).

## 1.4.0

- Landform templates are recipes of heightmap steps (hill / pit / range / strait / sink / raise / mask). The left panel lists them; you can add, delete, and reset before generating.

## 1.3.0

- Shareable query strings (`?seed=&landform=&extent=&style=`) so a map can be opened from a link. Header **链接** copies it. Opening a seed URL skips autosave restore.
- Atlas labels: continent and sea names at fit view, realm names at capitals. Zoom in for towns.
- Neighbor diplomacy (ally / peace / rival / war) in the inspector and nation roster.
- Staged generation checklist, confirm before replacing an edited world, burg rank editor in the inspector.
- Cache-busting asset query, web app manifest, Open Graph tags.

## 1.2.0

- Landform templates: continents, pangea, archipelago, island, peninsula, isthmus, inland sea, lakes. Tectonics still carve belts; the template decides the silhouette.
- Religions (folk per culture, organized creeds from great cities) and a dedicated layer.
- Named geographic features: continents, islands, lakes, seas.
- IndexedDB autosave so large maps survive refresh; six named slots beside JSON export.
- Map status bar, header panel toggles, longer toasts, print stylesheet, document title follows the map name.
- Fixed missing `loadLocal` export that blanked the page after the 1.1 persistence wiring.

## 1.1.0

- Cultures, routes, markers, provinces, and layer presets (height / temperature / precipitation / cultural / political).
- Independent society re-roll, search roster, measure tool, notes, help overlay.
- Autosave restores on refresh instead of silently generating a new world.
- Generation runs in a module worker with staged progress; UI no longer freezes the tab.
- Label collision, collapsible panels, in-app dialogs instead of `window.prompt`.
- Pull-request CI (`npm test`).

## 1.0.0

- Plate tectonics, hydrology, climate, biomes, settlements, Canvas 2D atlas with LOD zoom.
