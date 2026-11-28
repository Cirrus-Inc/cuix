# Changelog

Every tag, newest first. Entries up to `v0.7.0` were written against the former private repository (now `Cirrus-Inc/cuix-legacy`); its issues that moved here are cited as `Cirrus-Inc/cuix#N` with their number here, everything else as `Cirrus-Inc/cuix-legacy#N`; `v0.1.0` and `v0.2.0` were tagged there only and are not installable. Install a tag with `npm i @cirrus/cuix@github:Cirrus-Inc/cuix#vX.Y.Z`. Breaking changes are token renames and removals and component API breaks; removed tokens are kept as hand-written deprecated aliases for one minor first. GitHub Releases carry the same notes, generated from merged PR titles. Every PR adds its bullet under `[Unreleased]`; `scripts/release.sh` folds them into the new tag's section.

## [Unreleased]

- docs: add local Claude Code rules in `.claude/CLAUDE.md` (commands, PR checklist, settled decisions, gates, release and `dist/`, ports) and a one-line `AGENTS.md` that imports it for other tools.
- feat(map): the count badge keeps the marker's shape, and a count of 1 can be badged. `UsMap` drew a point with `count > 1` as the badge alone, so a triangle of 2 became a circle and the shape stopped carrying the category; the `Marker` is now always drawn and the badge sits over its top-right corner (same `cuix-map-badge` ring in the shape's colour, same `99+` over 99), with the focus ring and the tooltip's offset following the taller box. New `UsMap` prop `badgeFrom?: 1 | 2` (default 2) is the lowest `count` that badges: at the default nothing about which points are badged changes (a point without `count`, or with `count` 1, is still a bare marker), and `badgeFrom={1}` badges a count of 1 too, so "1 open position" reads as a number rather than as none. `groupPoints` is unchanged and still sets `count` on 1-member groups, which `badgeFrom={1}` therefore badges. `StreetMap` gains the same: `StreetPin.count?: number` draws that badge over the pin's top-right corner, inside the pin's 44px box (its target is unchanged), gated by the same new `badgeFrom?: 1 | 2` prop; a pin's count is its own and is never added into a cluster bubble's. The badge is visual only in both: say the number in the point's `name` or the pin's `label` too. Closes Cirrus-Inc/cuix#118

## [0.19.0] - 2026-11-02

- feat(map): `StreetMap` gains `shapes?: readonly StreetShape[]`, additive: polygons and lines in lng/lat drawn under the pins. `StreetShape` is `{ id, coordinates, kind?: 'polygon' | 'line', color?, fillOpacity?, lineWidth? }` (exported from `@cirrus/cuix/map/street`): `coordinates` are rings of `[lng, lat]`, the first the outer ring (a polygon ring is closed if it is not; a `line` uses one ring and is not closed); `color` is a `MapColors` key or a CSS colour, default the focus ring colour, resolved through `--cuix-map-*` when the shapes are set; `fillOpacity` defaults to 0.08 and `lineWidth` to 2 px. One GeoJSON source, `cuix-street-shapes`, feeds a `fill` layer (polygons only) and a `line` layer with data-driven paint (`['get', 'color']`, `['get', 'fillOpacity']`, `['get', 'lineWidth']`), both added before the pin layer, so pins, bubbles, popups and tooltips keep their stacking and hit areas; `setData` runs when `shapes` changes by value, the layers are removed on unmount and re-added on a style reload, as the pins' source is. Shapes are not interactive: no pointer events, no focus stop, no accessible name. Without `shapes` nothing is added. Closes Cirrus-Inc/cuix#113

## [0.18.1] - 2026-11-01

### Fixed

- fix(map): `UsMap` pans at a county focus without a zoom step first. With `focus` set, the camera fits that county and so shows only part of the state, but `commit()` and `clampShift()` read "nothing to pan" as "the zoom is 1" and zeroed every drag, arrow key and pinch until the first `+`. Pan is now allowed whenever the camera shows less than the whole state (`zoom > ZOOM_MIN || focused`), clamped to the state box as before (`KEEP`, a quarter of its smaller side in view); `clampShift` takes the rule as a new trailing `canPan` argument, defaulting to `zoom > ZOOM_MIN`, so its signature stays backwards compatible. Fit and the grab cursor follow the same rule: Fit is live whenever there is a pan to clear and returns to the fit camera. A state fit at zoom 1 still does not pan. Closes Cirrus-Inc/cuix#110

## [0.18.0] - 2026-10-29

- feat(map): `UsMap` pin mode, a map-space overlay and the `albersUsa` inverse, all additive and state level only. `onMapClick?: (p: { x: number; y: number }) => void`: while set, a single left click anywhere on the map (county, water or marker) reports the point in the 975x610 map space and fires nothing else (no `onSelect`, `onSelectPoint`, `onBack`), at any zoom or pan; Enter or Space on a county reports the centre of its box, on a marker its point; hover and the gestures keep working, with gestures on the click waits out the 250ms double-click window so a double-click only zooms, and the svg gets `cuix-map-pin` (crosshair) in place of `cuix-map-zoomout`. `overlay?: ReactNode` is drawn inside the camera in map space, above the county fills, outlines and labels and below the markers, `aria-hidden` and `pointer-events: none`. New export `albersUsaInvert(x, y): [lng, lat] | null`, d3-geo's `albersUsa().invert` for the same scale and translate (null outside the piece the point falls in). Closes Cirrus-Inc/cuix#106

## [0.17.0] - 2026-10-29

- feat(map): `UsMap` behaves like Google Maps at the state level. **On by default** (behaviour change for every existing state-level map; `gestures={false}` restores the static map): wheel or trackpad scroll zooms about the pointer (native non-passive listener, `preventDefault` only while over the map, deltas normalised and capped per event), a Mac trackpad pinch zooms the same way, double-click zooms one step about the click point, press-and-drag pans (grab / grabbing cursors, Pointer Events with capture), touch pans with one finger and pinches with two (the map's svg is `touch-action: pan-y` at the fit, so a phone page still scrolls over it, and `none` once zoomed in), and with the map's svg focused the arrows pan and `+` / `=` / `-` zoom (one new tab stop; a focused county or marker keeps its keys). A drag of more than 4px fires no `onSelect`, `onSelectPoint` or `onBack` on release and suppresses hover; the second click of a double-click no longer calls `onSelect` / `onSelectPoint`, and with gestures on `onBack` waits 250ms after a click on empty map so a double-click there can zoom. The pan is clamped so the state keeps a quarter of its smaller side in view, and resets with the fit and at zoom 1 (Fit clears it). Controlled `zoom` / `onZoomChange` keeps working and reports every gesture; `zoomControls={false}` apps get the gestures too. New props: `gestures?: boolean` (default true), `wheelZoom?: 'plain' | 'modifier'` (default `plain`; `modifier` needs ctrl or cmd, a pinch always zooms) and `onSelectedBounds?: (rect: DOMRect | null) => void`, the `selected` county's on-screen rectangle in client px, fired after camera changes, resizes and scrolls. New maths: `viewCamera`, `zoomAbout`, `panBy`, `clampShift`, `isDrag`, `wheelZoomFactor`, `clientToView`, `screenRect`, `Shift`, `ZERO`, `DRAG_THRESHOLD`, `WHEEL_MAX`, `KEEP`. Closes Cirrus-Inc/cuix#98

## [0.16.0] - 2026-10-29

- feat(map): `UsMap` gains `selected?: string | null`, additive: a county of `counties` kept drawn with the focus ring's look (the same `cuix-map-ring-band` + `cuix-map-ring-line` paths, so 2px non-scaling at every zoom and `Highlight` in forced colours), state level only. It sits above the county fills, labels and state outline and below the transient focus ring and the points, has `pointer-events: none`, and does not change the county's tab stop, click or hover. Ignored when the FIPS is not in `counties` or the shapes have not loaded. `highlight` is unchanged. Closes Cirrus-Inc/cuix#101

## [0.15.0] - 2026-10-29

- feat(map): `MapRegion` gains `shade?: string` and `detail?: string`, additive. `shade` is any CSS colour drawn as the region's fill in place of the bucket's fill or hatch (a count layer); the bucket's outline stays, so colour is never the only encoding, and the label stays haloed even on a `solid` region (only a solid region without `shade` knocks it out). `MapSwatch({ bucket, shade })` draws the same for a legend; its `bucket` is now optional (default `none`). `detail` renders as a `<title>` on the region at the state and county levels, like `MapPoint.detail`. Closes Cirrus-Inc/cuix#95

## [0.14.0] - 2026-10-29

- feat(map): `UsMap` zooms at the state level and can draw a bold county grid. A built-in `+` / `−` / Fit group (44px, keyboard reachable, `aria-disabled` at the clamps; `zoomControls={false}` hides it, `zoomLabels` names it) scales the fit camera 1×–8× about the centre in 1.5× steps; `zoom` + `onZoomChange` make it controlled from the app's toolbar. Off-screen counties and points leave the tab order while zoomed. `countyOutline="bold"` draws the state's county borders at 2px in `border-strong` (default `hairline`), separate from `highlight`. New maths: `zoomCamera`, `clampZoom`, `stepZoom`, `ZOOM_MIN` / `ZOOM_MAX` / `ZOOM_STEP`. No prop or export changes, but the group is on by default: every existing state-level map gains it in its top-right corner on upgrade; pass `zoomControls={false}` to keep the previous look. A controlled `zoom` is not reset when `level` or `focus` changes; the app resets it. Closes Cirrus-Inc/cuix#92

## [0.13.1] - 2026-10-23

- fix(street): a `StreetMap` cluster bubble from the previous zoom no longer stays on screen next to the bubbles and pins it split into. While a zoom's tiles load, MapLibre keeps the loaded parent tiles as cover and returns their clusters too; the last tile's `sourcedata` was the final refresh and still saw them. The bubbles are now also refreshed on `idle`, once every tile is loaded and rendered. Closes Cirrus-Inc/cuix#85

## [0.13.0] - 2026-10-23

- feat(map): `StreetMap`'s `cluster.layers?: string[]` names the layers that cluster; a pin of any other layer is never in a bubble and is always its own marker while in view, stacked above every bubble and clustered pin (by layer rank among unclustered pins). Bubble colour, counts, name and `StreetCluster.layers` cover the clustered layers only. Additive: omitted, every layer clusters as before. Closes Cirrus-Inc/cuix#83

## [0.12.0] - 2026-10-23

- **Behaviour change** feat(map): `StreetMap`'s `layers` order is now its stacking order, last layer on top (it used to set only shapes and colours). A consumer that lists its most important layer first, as a legend does (`['customer', 'school']`), now gets that layer drawn under the others and mixed cluster bubbles in the other layer's colour: pass `[...layers].reverse()` to the map and keep the legend order. HIVE and LuxReach should check their order on the bump.
- **Behaviour change** fix(map): with no `bounds` or `center`, `StreetMap` fits the extent of the first non-empty `pins` only; a later `pins` no longer refits the camera, so pins fetched from `onMoveEnd` cannot loop the camera. `bounds` and `center`/`zoom` still move it whenever their values change.
- feat(map): `StreetMap` clusters, reports its viewport, stacks layers and shows a hover tooltip. `cluster: { radius?, maxZoom?, label? }` (opt-in) clusters with MapLibre's GeoJSON source and draws only the bubbles and pins in view as DOM controls, so ~5,000 pins stay responsive; a bubble takes the colour and shape of the top-most layer among its members and is named by its count per layer; a click zooms in, or `onSelectCluster(c)`. `onMoveEnd({ bbox, zoom })` is debounced 200 ms and also fires once with the initial view. `layers` order is the stacking order, last on top (z-index; tab order stays by label). `tooltip(pin)` on hover and keyboard focus, defaulting to the pin `label`. `onSelectPin` and the `label` accessible name are unchanged. `docs/map.md` documents the MapLibre worker a Vite production build needs (`setWorkerUrl` through `loadMapLibre`). Closes Cirrus-Inc/cuix#79

## [0.11.0] - 2026-10-22

- feat(map): new `@cirrus/cuix/map` subpath, the districts map promoted from HIVE (ADR-0012 §6) with the union of HIVE's and LuxReach's copies: `UsMap` (US → state → county camera, regions in three buckets, points with shape, colour, tooltip and a number badge for groups, `focus`, `highlight`, `onHover`, `onBack`, `loadCounties`), `LayersPanel` (one controlled switch per layer with swatch, count and a disabled `hint`), `albersUsa`, the camera maths and `groupPoints`. It imports nothing from `./react` or `./theme`: colours are CSS custom properties (`--cuix-map-*`, then the cuix token, then the core day value; or the `colors` prop) in one stylesheet React hoists, and the tooltip is built in or replaced through `renderTooltip` / `wrapPoint`. Geometry ships per state under `@cirrus/cuix/map/geo/US-XX` (51 files, lazy, never one bundle) plus `/map/geo/usStates` and `/map/geo/usStateIndex`, generated by `scripts/gen-us-map.mjs` (byte-identical to HIVE's output). `@cirrus/cuix/map/street`: `StreetMap`, the district level on MapLibre GL with OpenFreeMap Liberty by default, pins by layer and a `renderPopup` slot; `maplibre-gl` (`^6`) is a new optional peer, loaded by a dynamic import, and the app imports its CSS. `consumer-smoke` now also installs the tarball with no peer but React and renders the map. Closes Cirrus-Inc/cuix#74

## [0.10.1] - 2026-10-21

- fix(react): a `required` `Select` in a `<form>` shows the validation message on the trigger. Radix's hidden `<select required>` anchored the browser bubble to a 1px element; `Select` now captures `invalid` on the form, cancels that bubble, focuses the trigger (first invalid control only) and renders the browser's message under it (`role="alert"`, `aria-describedby`, `aria-invalid`). Only on a user submit (a silent `checkValidity()` neither focuses nor shows it). Empty submit is still blocked natively; a `Field` `error` takes precedence. Closes Cirrus-Inc/cuix#71

## [0.10.0] - 2026-10-15

- feat(react): `AppShell` gets `pane` and `tabs` props. `pane` (usually the new `AppShellPane`: an `<aside>` named by its `h2`, optional close button, one scroller) is a 400px column fixed on the right from `lg` up (`w-100`, no new token); the content wrapper pads for it (`lg:pr-100`). `tabs` (usually the new `BottomTabs` / `BottomTab`, 44px targets, `aria-current`) renders in flow after `main`, `sticky bottom-0 lg:hidden`. Behaviour change: the `AppShell` root is now a flex column instead of a block, with the content wrapper `flex-1`; and while `tabs` is set it sets `scroll-padding-bottom` to the bar's height so focus is never obscured (2.4.12). Completes Cirrus-Inc/cuix#33 items 2-3
- test(e2e): the tabbable-element count in the focus-ring test counts only rendered elements (breakpoint-hidden items are not in the tab order); `?tabs=1` turns the playground's tab bar on for its own tests

## [0.9.0] - 2026-10-15

- feat(react): `AppShell` collapses its sidebar to an icon rail. New `collapsed` and `sidebarId` props (controlled; the app stores the choice), `Sidebar`, `SidebarSection`, `SidebarItem` (router links through `asChild`; in rail mode the label is `sr-only` and a right-side `Tooltip` shows it), `SidebarToggle` and `useStoredBoolean` (`'1'` / `'0'` in `localStorage`, same as HIVE's `useStoredFlag`). Behaviour change: from `lg` up the sidebar column is now `fixed` under the header and the content wrapper pads for it (`lg:pl-sidebar` / `lg:pl-rail`), so it stays in view while the page scrolls instead of scrolling away; an app that padded for the column itself should drop that padding, and a custom `<nav>` passed as `sidebar` needs its own scroller (the column does not scroll; `Sidebar` has one). Side pane and bottom tabs remain (Cirrus-Inc/cuix#33 item 1 only)

## [0.8.0] - 2026-10-15

- **BREAKING** chore: the package `lumux` is now `@cirrus/cuix` and the repository moved to `Cirrus-Inc/cuix` (was `danieloceno/lumux`); no alias for the old name. Install with `"@cirrus/cuix": "github:Cirrus-Inc/cuix#vX.Y.Z"` and import from `@cirrus/cuix/react`, `@cirrus/cuix/theme`, `@cirrus/cuix/tokens.css`, `@cirrus/cuix/theme.css`, `@cirrus/cuix/eslint` (subpaths unchanged). Renamed: every CSS custom property `--lumux-*` to `--cuix-*` (including `--ease-lumux`, `--animate-lumux-spin` and the `lumux-spin` keyframes, now `--ease-cuix`, `--animate-cuix-spin`, `cuix-spin`, so the Tailwind utilities `ease-lumux` and `animate-lumux-spin` in consumer markup become `ease-cuix` and `animate-cuix-spin`); the theme storage key `lumux-theme` to `cuix-theme` (a stored choice resets once unless the app mounts `<ThemeProvider legacy={{ key: "lumux-theme" }}>` for a release); `theme-init.js` and `theme-init.sha256` change with it, so apps that inline the script must copy the new bytes and CSP hash; the gates config `lumux-gates.json` to `cuix-gates.json` and `lumux-gates.baseline.json` to `cuix-gates.baseline.json` (rename both in a consumer and the config's `baseline` key, then re-run `install-gates.sh` from its new path `node_modules/@cirrus/cuix/scripts/`; it stops while only `lumux-gates.json` exists); the env var `LUMUX_GATES` to `CUIX_GATES`; the ESLint export's conventional import name `lumuxA11y` to `cuixA11y`. Demo moved to https://cirrus-inc.github.io/cuix/

## [0.7.0] - 2026-10-14

Breaking: `Select` is now a Radix Select with an `options` prop, not a native `<select>` with `<option>` children. Forms that want the platform control rename it to `NativeSelect`, which is the previous component unchanged. `@radix-ui/react-select` joins the optional peers (`^2`): the `lumux/react` barrel imports it, so a React consumer must `npm i @radix-ui/react-select` when it moves to this release, Select user or not, or its build fails to resolve it.

- feat(tokens): `hive` family, `hive-day` (light) and `hive-night` (dark), from the HIVE mockup palette at the same AAA gate (504/504 pairs, no exception list); failing mockup values moved to the nearest passing colour and are listed in docs/tokens.md#hive-deviations. `hive-day`'s accent is ink, not coral (coral at 7:1 is brick and collides with `danger`). `theme-init.js`, its sha256, `ThemeSwitcher` labels (`Hive Day`, `Hive Night`) and the playground cover both; `SYSTEM_THEME` is unchanged. Apps that inline `theme-init.js` must copy the new bytes and CSP hash (Cirrus-Inc/cuix#34)
- feat(react): `Select` on `@radix-ui/react-select`: the same themed popup in every browser (Safari's native popup followed the OS), items styled like `Menu` (44px, tokens, check on the selected one, `forced-selected` in forced colors), chevron trigger, `Field` wiring through the same props as `Input` so the label focuses the trigger; the native control stays as `NativeSelect` (Cirrus-Inc/cuix#35)
- chore(ci): `consumer-smoke` job (`npm run smoke:consumer`, also run by `scripts/release.sh` before tagging) packs the package, installs the tarball into a Vite + React 19 + Tailwind 4 app (`tests/consumer`) and fails on a missing `exports` target, types that do not resolve under `moduleResolution: bundler`, component classes Tailwind does not find, or an SSR `renderToString` of any exported component that breaks (Cirrus-Inc/cuix-legacy#27)
- docs: README accuracy pass for v0.5.0
- docs: getting-started covers the `git` a Docker builder stage needs for the GitHub pin, `ThemeProvider` wrapping unauthenticated pages, the byte-exact `theme-init.sha256` (trailing newline, no `trim()`), and monorepo installs that nest lumux under the workspace (Cirrus-Inc/cuix#40)
- chore(release): `scripts/release.sh` folds `[Unreleased]` into a dated `[X.Y.Z]` section with its release link (`scripts/fold-changelog.sh`), opens a fresh `[Unreleased]`, commits `CHANGELOG.md` on the release commit and fails when `[Unreleased]` has no bullets (Cirrus-Inc/cuix#36)

## [0.5.0] - 2026-10-14

- fix(react): `Checkbox` and `RadioGroup` draw their box, circle and checked mark with tokens (`border-strong` edge, `danger` when invalid, `accent` / `accent-foreground` when checked, a dash for `indeterminate`) instead of the browser's `accent-color` rendering, and `check:contrast` derives control edges (`border-*`) at 3:1, so 1.4.11 is verified in all six themes (Cirrus-Inc/cuix#44)
- fix(react): the `danger-outline` `Button` hover uses `danger-on-soft` on `danger-soft` (7.06:1 in `midnight`, was 6.69:1); `check:contrast` now derives the fg/bg pairs components render, per state, from their class strings and fails on any pair `PAIRS` does not list (Cirrus-Inc/cuix#54)
- fix(tokens): `forced-selected` wins over `bg-*` / `text-*` in forced colors, so the selected `SegmentedControl` segment and `ThemeSwitcher` button are painted `Highlight` / `HighlightText` as documented (Chromium kept `bg-accent`)
- chore(test): `E2E_PORT` moves the Playwright server off 5179, so a second worktree tests its own code
- fix(react): `Dialog`, `Sheet` and `Drawer` return focus to the clicked opener in Safari, which does not focus a clicked button, by falling back to the pointer target when nothing was focused at open (Cirrus-Inc/cuix#39)
- fix(tooling): `install-gates.sh` rejects a `--src` / `--ui` value that starts with `--`, so `--src --ui x` is a usage error
- fix(react): a `Menu` item `id` with whitespace no longer breaks the disabled reason's `aria-describedby`; the reason's element id is built from the item index
- chore(ci): workflow action SHA pin comments name the exact version (checkout and setup-node v4.4.0, upload-pages-artifact v3.0.1, deploy-pages v4.0.5)
- docs: reconcile docs with code: `ConfirmInline` anatomy and focus after `onConfirm`, axe covers resting states only, the token alias policy is a rule for authors, not a build feature (Cirrus-Inc/cuix#47)
- fix(react): a `Toast` with an `action` no longer auto-dismisses (an Undo is a function with a time limit, WCAG 2.2.1 / 2.2.3); it is announced with an action hint ("Entry deleted. Undo available.", `ToastLabels.actionHint` is optional); the polite and assertive live regions are emptied 5 s after the last toast of their kind is gone; `ToastItem.seq` is marked `@internal`; a full stack pushes out the oldest toast without an action before an Undo (Cirrus-Inc/cuix#52)

## [0.4.0] - 2026-10-14

Breaking: `ToastItem` (returned by `useToastLog()`) gained a required `seq: number`. Code that builds `ToastItem` values by hand, such as test fixtures, must add it; `ToastProvider` sets it. It is internal and is marked so from the next release.

- docs(react): document that the native `Select` popup follows the page `color-scheme` in Chrome and the OS in Safari and mobile pickers, and test the scheme without `data-theme` (Cirrus-Inc/cuix#41)
- feat(react): add `headingLevel` (2-6, default 3) to `Card` so its title fits the page heading outline (Cirrus-Inc/cuix#45)
- fix(react): `Field` labels the control by its own `id` when it has one, so `<Field label="Email"><Input id="email" /></Field>` keeps its accessible name (Cirrus-Inc/cuix#50)
- fix(react): a third nested `Dialog` logs a dev-only `console.error` instead of throwing, so production bundles never unmount the tree (Cirrus-Inc/cuix#56)
- fix(react): `ToastProvider` renders persistent polite and assertive live regions and writes each toast into them, so success and info toasts are announced reliably; the visible toast no longer carries a live role (Cirrus-Inc/cuix#57)
- fix(tokens): `theme.css` ships `@source "./react"`, so consumers no longer add a `node_modules` path to their CSS and overlays cannot render unstyled from a wrong path (Cirrus-Inc/cuix#55)
- docs: document the full provider stack (`TooltipProvider`, `ToastProvider`), a Vite recipe that injects `theme-init.js`, a new product checklist and HIVE as a consumer; ship `dist/theme-init.sha256` (`lumux/theme-init.sha256`) as the CSP hash (Cirrus-Inc/cuix#53)
- chore(tooling): `install-gates.sh` reports a missing `--src` / `--ui` value, surfaces the gate's error when the baseline cannot be written, and says when `--src` / `--ui` are ignored; `ThemeProvider` follows theme changes from other tabs; `Menu` items accept an optional `id` key; add `sideEffects` to `package.json` (Cirrus-Inc/cuix#43)
- chore(ci): least-privilege `permissions`, `concurrency` and commit-SHA-pinned actions in the workflows; add grouped Dependabot updates (npm weekly, github-actions monthly); run the overlay e2e specs on WebKit as well as Chromium; the focus-return specs open their dialog by keyboard because WebKit does not focus a clicked button (Cirrus-Inc/cuix#46)

## [0.3.0] - 2026-10-08

Phase 2 complete: overlays, content and feedback components, own `ToastProvider` (no sonner), three installable gates via `scripts/install-gates.sh`.

- feat(gates): installable gates and component docs (Cirrus-Inc/cuix-legacy#16)
- feat(react): content and feedback: Card, Badge, EmptyState, ConfirmInline, Toast (Cirrus-Inc/cuix-legacy#15)
- chore(demo): publish the playground to GitHub Pages from main (Cirrus-Inc/cuix-legacy#14)
- feat(react): overlays: Dialog, Sheet, Drawer, Tooltip, Menu, Popover (Cirrus-Inc/cuix-legacy#13)
- Sync community files, `ARCHITECTURE.md` and the README License / Roadmap sections from `Cirrus-Inc/cuix`; `scripts/release.sh` can now cut a tag at the current `package.json` version.
- Add MIT `LICENSE`, `CONTRIBUTING.md`, `SECURITY.md` and this changelog; add package metadata (`license`, `repository`, `homepage`, `bugs`, `description`, `keywords`).
- Remove internal analysis prompts and private product inventories from the repository and from `ARCHITECTURE.md`; the install no longer mentions private-repo access.
- Add `CODEOWNERS`, a pull request template and bug / feature issue templates.
- chore(release): sync the install pin and release notes on release (Cirrus-Inc/cuix-legacy#18)

## 0.2.0 - 2026-10-08

Six named themes (core day/night + extended dawn/midnight/forest/ocean) at AAA, Phase 2a foundation and 2b forms, `/eslint` config, `tokens.host.css`.

- docs(tokens): sync README and docs with the six-theme system (Cirrus-Inc/cuix-legacy#10)
- feat(tokens): six themes: core pair + extended four at AAA (Cirrus-Inc/cuix-legacy#9)
- feat(react): forms (Cirrus-Inc/cuix-legacy#8)
- feat(tokens): square radius: control 4, inset 2, card 8, no pill chips (Cirrus-Inc/cuix-legacy#7)
- feat(react): React foundation, Button family, a11y harness (Cirrus-Inc/cuix-legacy#6)
- feat(tokens): add `tokens.host.css` for shadow-root consumers (Cirrus-Inc/cuix-legacy#5)

## 0.1.0 - 2026-10-04

Phase 1: core day/night tokens at AAA, generated `tokens.css` / `theme.css` / `tokens.embed.css`, contrast gate.

- feat(tokens): core tokens, generated CSS, AAA contrast gate (Cirrus-Inc/cuix-legacy#3)
- docs(tokens): adopt core day/night as the only palette at AAA (Cirrus-Inc/cuix-legacy#2)
- docs: README with Mermaid, badges and decision index (Cirrus-Inc/cuix-legacy#1)

[Unreleased]: https://github.com/Cirrus-Inc/cuix/compare/v0.19.0...HEAD
[0.19.0]: https://github.com/Cirrus-Inc/cuix/releases/tag/v0.19.0
[0.18.1]: https://github.com/Cirrus-Inc/cuix/releases/tag/v0.18.1
[0.18.0]: https://github.com/Cirrus-Inc/cuix/releases/tag/v0.18.0
[0.17.0]: https://github.com/Cirrus-Inc/cuix/releases/tag/v0.17.0
[0.16.0]: https://github.com/Cirrus-Inc/cuix/releases/tag/v0.16.0
[0.15.0]: https://github.com/Cirrus-Inc/cuix/releases/tag/v0.15.0
[0.14.0]: https://github.com/Cirrus-Inc/cuix/releases/tag/v0.14.0
[0.13.1]: https://github.com/Cirrus-Inc/cuix/releases/tag/v0.13.1
[0.13.0]: https://github.com/Cirrus-Inc/cuix/releases/tag/v0.13.0
[0.12.0]: https://github.com/Cirrus-Inc/cuix/releases/tag/v0.12.0
[0.11.0]: https://github.com/Cirrus-Inc/cuix/releases/tag/v0.11.0
[0.10.1]: https://github.com/Cirrus-Inc/cuix/releases/tag/v0.10.1
[0.10.0]: https://github.com/Cirrus-Inc/cuix/releases/tag/v0.10.0
[0.9.0]: https://github.com/Cirrus-Inc/cuix/releases/tag/v0.9.0
[0.8.0]: https://github.com/Cirrus-Inc/cuix/releases/tag/v0.8.0
[0.7.0]: https://github.com/Cirrus-Inc/cuix/releases/tag/v0.7.0
[0.5.0]: https://github.com/Cirrus-Inc/cuix/releases/tag/v0.5.0
[0.4.0]: https://github.com/Cirrus-Inc/cuix/releases/tag/v0.4.0
[0.3.0]: https://github.com/Cirrus-Inc/cuix/releases/tag/v0.3.0
