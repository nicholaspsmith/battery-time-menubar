# Changelog

Every push to `main` is a release. Before pushing, add a `## [X.Y.Z] - YYYY-MM-DD`
section at the top with `- ` entries (minor for features, patch for fixes); if an
`## [Unreleased]` section is waiting, turn it into that section. GitHub tags it
and publishes the section as the release notes; a push or pull request
without one is refused (`[no release]` in the tip commit is the only exception).
Versions follow [Semantic Versioning](https://semver.org/). The full rule:
[StatusItemKit — Releases](https://github.com/nicholaspsmith/StatusItemKit#releases-every-push-is-one).

## [1.26.1] - 2026-12-09

- Updated StatusItemKit to 0.40.1
- No user-visible changes.

## [1.26.0] - 2026-11-10

- Updated StatusItemKit to 0.40.0
- `IconTilePicker` can space its tiles evenly: given a `columnWidth` (`IconTilePicker.columnWidth(for:)` spreads them across the form) each tile sits in a column of that width whatever its name, and a long name shrinks slightly to fit instead of being cut off.

## [1.25.0] - 2026-11-10

- Updated StatusItemKit to 0.39.0
- New `MeterColor.healthAdaptive` (and `healthOnDark`): the usage ramp for a menu's bars and text. It is bright on a dark menu and deep on a light one, so it reads on both.
- The owl's pupils stand out from his eyes at every usage. The green-to-red ramp is now a brighter green (`#00860B`) deepening through orange to a strong red (`#A50000`), in place of a light orange-red that washed out against a tired, pink eye.

## [1.24.0] - 2026-11-05

- After you plug in or unplug, an analog clock takes the time's place until macOS has worked out the real time to full or empty, its hands spinning backwards like a watch being wound. Under Reduce Motion its hands stay still.
- Preferences ▸ Menu Bar Shows ▸ Clock while estimating turns the clock off; Battery Time's own estimate then shows from the start.
- On battery or charging, the menu bar now always shows a time or the clock, never `--:--` or a blank. If macOS has no estimate, Battery Time works out its own, including a new time to full.
- The final stretch of charging ("finishing charge") now counts as charging, so it shows a time to full and Volta keeps sipping.
- Battery Stats says "Charging (estimating...)" while the time to full isn't ready.

## [1.23.3] - 2026-11-03

- Updated StatusItemKit to 0.38.4
- The Battery Stats section no longer widens the menu when opened, keeping the menu width consistent whether the section is folded or expanded.

## [1.23.2] - 2026-11-03

- Updated StatusItemKit to 0.38.3
- Fixed a bug where clicking a folding menu heading did nothing.

## [1.23.1] - 2026-11-03

- The README's version line now matches the release, and the 1.23.0 notes below say what that release actually changed.

## [1.23.0] - 2026-11-03

- Built against StatusItemKit 0.38.2: a menu row with a status dot lines up with the rows around it and is no longer clipped.

## [1.22.0] - 2026-11-03

- Removed Battery Life Tips. In practice it only ever repeated the same low-charge advice; the other tips (running hot, hours at full charge, a high cycle count) rarely apply.

## [1.21.0] - 2026-11-03

- Picking an Energy Mode now leaves the menu open, with the tick moving to your choice (or staying put if macOS refuses the change).
- "Battery Life Tips" is now "Battery Life Tips…", since it opens a dialog; it and Open Battery Settings… still close the menu.
- The Battery Stats heading, its rows and the Preferences window now use the shared Menumon components, so they look and behave like the other apps'.

## [1.20.0] - 2026-11-03

- The battery stats (charge, time left, health, power, adapter, temperature and the 24-hour usage) now fold under a **Battery Stats** heading, folded at first. Its chevron points down while folded and up while open, clicking it keeps the menu open, and it remembers how you left it.
- Settings have moved from a submenu to a **Preferences…** window (⌘,), as in Mac Daddy: what the menu bar shows, Animate Volta, the temperature unit, Start at Login and the version.
- Battery Life Tips no longer repeats the same advice: a tip retires after you have seen it three times and comes back only once its condition has cleared and returned. With nothing new to say, the menu item hides.

## [1.19.1] - 2026-11-02

- The battery level indicator now remains visible in grey when the monitor is offline or permissions are missing, instead of disappearing entirely.

## [1.19.0] - 2026-11-02

- No user-visible changes.

## [1.18.0] - 2026-11-01

- No user-visible changes.

## [1.17.0] - 2026-10-20

- The Icon picker has moved from the Settings submenu to the main menu, appearing directly below the Settings option and above Quit.

## [1.16.1] - 2026-10-20

- `install.sh` now hands the install to parity on a Mac parity syncs, instead of building a second copy of the app that macOS could launch in place of parity's. `PARITY=off ./install.sh` still builds it locally.

## [1.16.0] - 2026-10-20

- Battery Time's menu bar icon now updates with significantly less CPU usage, resulting in smoother performance and lower battery drain.

## [1.15.0] - 2026-10-15

- The owl icon now supports custom pupil colors, allowing users to choose their preferred color instead of the default green-to-red gradient.

## [1.14.0] - 2026-10-15

- Carol now sleeps in the menu bar, with her eyes closing, body breathing, and Zs floating above her head.

## [1.13.0] - 2026-10-15

- Volta has a new face in BMO's proportions: small dot eyes set wide and a wide, shallow mouth, with an open D grin when his charge sloshes
- He idles all the time. On battery he glances side to side, blinks, sighs now and then and yawns (more often, with drooping lids, at 20% and below). Charging he peeks out between sips. Full he dozes, stirring now and then for a look round and a yawn
- Settings ▸ Animate Volta turns the idle off. Reduce Motion stills him entirely, and he stops drawing while the display sleeps
- The README's menu-bar screenshots show the current Volta

## [1.12.0] - 2026-10-15

- Carol's headband no longer gets cut off at the top of the icon, and her head movement is now smoother and more natural.
- Carol's walking animation is now smoother and more responsive to changes in her pace.

## [1.11.0] - 2026-10-15

- The caterpillar icon in the menu bar now supports a walking animation, adding a new visual state to the character.

## [1.10.0] - 2026-10-14

- Volta now looks brand new down to 92.5% battery health (he used to wrinkle from 99%), then wears out all the way to 40%: wrinkles, then a grandpa's brows, eye bags and heavy lids, then a crack with a band-aid on it, then drips of his charge (in its colour) and a spreading puddle, and finally the patch gives way, an eye goes ✕ and his terminal falls off into the puddle
- Health thresholds use the exact capacity ratio, so 92.9% no longer counts as 92%
- While charging, Volta's straw is shaped like a 7, a short bend into his mouth on a long stem, and his cup is gone, so the straw reads clearly at menu-bar size

## [1.9.0] - 2026-10-09

- No user-visible changes.

## [1.8.0] - 2026-10-08

- No user-visible changes.

## [1.7.0] - 2026-10-07

- No user-visible changes.

## [1.6.4] - 2026-10-06

- Ticking a checkbox in the menu no longer closes it: Settings ▸ Menu bar shows… (Battery icon, Battery face, Percentage, Time remaining) and Start at Login stay open, and the menu-bar item redraws as you tick

## [1.6.3] - 2026-10-05

- Between sips Volta's charge settles: its ripple and bubbles fade and the edge goes flat as the straw drains, then come back as he starts the next sip

## [1.6.2] - 2026-10-05

- The app icon shows Volta as he looks on battery
- While charging, less of Volta's cup shows: just its rim and the drink, with a longer straw

## [1.6.1] - 2026-10-05

- New app icon: Volta as he looks in the menu bar

## [1.6.0] - 2026-10-05

- While charging, Volta drinks through a red bendy straw from a big cup in front of him: the charge climbs the straw, stays full for a few seconds while he gulps, then drains back for the next sip
- His burp no longer shows little cheeks either side of his mouth

## [1.5.0] - 2026-10-05

- feat: a Settings submenu holds Menu bar shows… (icon, face, percentage, time remaining) and the °C/°F switch, along with Start at Login and the version
- Quit now reads "Quit Battery Time"

## [1.4.0] - 2026-10-05

- While charging, bubbles run up Volta's straw into his mouth and his charge ripples and bubbles as it fills
- Volta's straw no longer has an outline
- feat: Volta ages with the battery: wrinkles deepen as health falls from 100% to 80%, and from 80% down he is a grandpa
- Health shows in the menu again on Macs whose battery no longer reports the old capacity keys

## [1.3.0] - 2026-10-05

- New app icon: Volta as he looks in the menu bar, a horizontal battery with round eyes and a smile
- Volta's straw has candy stripes right across it and only a gentle bend up to his mouth

## [1.2.2] - 2026-10-05

- Full and plugged in, Volta has no cheeks; they appear only while he burps

## [1.2.1] - 2026-10-05

- Volta's straw comes up from below the battery and into his mouth from the side
- Full and plugged in, he has small cheeks rather than big puffed ones

## [1.2.0] - 2026-10-05

- Charging, Volta (the battery face) drinks through a straw, a bead of charge running down it every couple of seconds
- Plugged in but not charging, he is stuffed — eyes closed, cheeks puffed, glowing yellow — instead of turning into a plug
- Once a minute he blinks while his charge sloshes from side to side, or burps when stuffed, taking his turn with the other Menumon mascots. Skipped under Reduce Motion

## [1.1.1] - 2026-09-28

- `install.sh` now installs the app: it builds Battery Time.app, links it into ~/Applications, asks whether to turn on Start at Login (skipped when it is already on, or when there is no terminal to ask in), and relaunches it. It also removes the retired SwiftBar plugin link and its power-watch launchd agent, which the app replaces. `./install.sh --swiftbar` still installs the plugin instead

## [1.1.0] - 2026-09-27

- With the face on, the battery is taller (17pt instead of 13pt) to make more of the menu bar's height and give the face room
- The battery face's mood follows the charge: a smile from 60%, a flat "meh" line from 35%, a slight frown below that, and a full frown when low
- The battery face stays visible across the empty part of the battery: where it crosses past the charge it is drawn in the menu-bar ink instead of cut out; over a Low Power Mode yellow fill it is drawn in black
- While charging, the face stays (instead of being replaced by the bolt): the fill turns green and it grins with happy ^ ^ eyes
- Plugged in but not charging (full, or macOS holding the charge at a limit), the battery becomes a smiling plug

## [1.0.1] - 2026-09-23

- chore: regenerate the menu-bar icon image

## [1.0.0] - 2026-09-23

- feat: the menu shows the version it was built from
- LICENSE: name the copyright holder above the MPL text
- License: Mozilla Public License 2.0
- docs: document the --login flag
- feat: --login on|off|status from the command line
- docs: Curtain is now Barn
- docs: Apollo Monitor described without the vendor name
- feat: the battery frowns when low, drawn in ink over the empty body
- docs: drop instructions that assume other software the reader may not use
- docs: the character menu-bar icon, rendered from code, and what its states mean
- fix: smaller battery face that stays inside the outline
- feat: a face on the battery glyph (Menu bar shows ▸ Battery face)
- feat: app icon from the Menubarn mascot
- docs: why a standalone app beats a SwiftBar plugin
- docs: README leads with the standalone app; SwiftBar plugin is the fallback
- docs: add the Menubarn mascot to the README
- Advertise the menu-bar suite
- feat: yield the status item during a curtain peek
- Run the pmset/ioreg poll off the main thread so it can't freeze the menu
- docs: document Start at Login options in the README
- fix: battery glyph uses opaque adaptive ink (not translucent labelColor)
- fix: battery glyph adapts to the menu-bar appearance
- docs: note the standalone Swift app
- feat: instant plug/unplug via IOKit power-source notifications
- feat: BatteryTime app (status glyph, full dropdown, polling)
- feat: battery glyph image (ported from render-title.swift)
- feat: 24h usage parse + battery tips triggers
- feat: battery math (health, humanize, temp, ETA stopgap)
- feat: ioreg AppleSmartBattery parsing
- feat: package skeleton + pmset -g batt parsing
- docs: add Swift app implementation plan
- docs: add menu-bar glyph states (charging/high-power/low-power/low/normal) to README
- feat: High Power = blue fill (incl. while charging), drop 💪
- feat: native-style battery glyph with %-left, 💪 High Power, fixed charging bolt
- feat: show 95% of macOS's remaining estimate
- change: cap only our stop-gap estimate, show macOS's estimate as-is
- feat: cap on-battery estimate at nominal; render whole hours as "Nh"
- feat: nominal time estimate on unplug when discharge draw is 0
- fix: battery glyph by default, bolt only while charging
- revert: menu bar back to bolt + time (drop the battery glyph)
- feat: show an instant time estimate on unplug before macOS computes one
- feat: visible charging bolt (outline halo) + circular Energy Mode icons
- feat: icon/%/time display toggles + native "Energy Mode" dropdown header
- feat: native-style battery icon in the menu bar
- feat: collapse battery tips to a "Battery Life Tips" item with a popup
- feat: behavior-based battery-longevity tips in the dropdown
- feat: 24-hour on-battery vs plugged usage in the dropdown
- feat: °C/°F temperature unit toggle in the dropdown
- feat: battery health, power draw, adapter & temp/voltage/charge in dropdown
- feat: 3-mode energy selector, hidden defaults, tight image-rendered title
- feat: bolt/ETA menu bar, details dropdown, instant plug/unplug updates
- feat: battery time-remaining menu-bar SwiftBar plugin
