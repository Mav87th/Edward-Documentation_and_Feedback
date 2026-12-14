# Edward — an automatic navigator for the DCS Mosquito

Edward is a mod for [DCS World](https://www.digitalcombatsimulator.com/) that gives the
de Havilland Mosquito F.B. Mk. VI the navigator it was built around. He reads the route, works the
fuel system, tunes the radios, calls the drift, and runs the bombing approach — from a radial menu
in the cockpit, opened with the `E` key (change it in the Mosquito's Controls).

Named after Edward Sismore, the RAF navigator who led the Mosquitos to Amiens prison in February
1944.

This repository holds the **documentation**, the **download**, and takes **bug reports and feature
requests**. The mod's source code lives elsewhere and is not public.

## Documentation

- **[Edward at a Glance](Edward_At_A_Glance.html)** — start here: what Edward does, one line per
  feature, where to start, and a clickable demonstration of the menu you can try in the browser
  without starting DCS.
- **[The Edward Menu](Edward_Menu_Overview.html)** — every wedge of the cockpit menu, what it
  does and what it shows, in full.
- **[Dead Reckoning Landmark Notes](DeadReckoning_Survey_Guide.html)** — the landmarks Edward calls
  out for dead reckoning, and how to add your own.
- **[Dead Reckoning — The Navigator's Calls](DeadReckoning_Rules.html)** — the full rules: how
  Edward chooses the landmarks along your route, and when, how and why he calls them in the air.

The last three are written in the manner of a wartime Air Publication, which felt like the right register for
an aeroplane of this vintage.

Also useful for anyone flying the Mosquito, with or without Edward:

- **[Mosquito FB VI fuel economy (AMPG)](Mosquito_AMPG.html)** — air miles per gallon measured in
  DCS at five heights, for each rpm, boost, mixture and radiator-shutter setting, with the
  recommended cruise setting at each height.

## Reporting a bug or asking for something

There are two forms (a free GitHub account is needed to send either):

- **[Report a bug](https://github.com/Mav87th/Edward-Documentation_and_Feedback/issues/new?template=bug_report.yml)** — something not working
- **[Request a feature](https://github.com/Mav87th/Edward-Documentation_and_Feedback/issues/new?template=feature_request.yml)** — an idea

Or see [all open issues](https://github.com/Mav87th/Edward-Documentation_and_Feedback/issues) first, in
case it has already been reported.

What helps most in a bug report:

- what you expected, and what happened instead
- which mission and which aircraft
- your `dcs.log`, or the part of it mentioning `EDWARD` — it is in
  `Saved Games\<your DCS folder>\Logs\dcs.log`
- whether it happens every time or only sometimes

Screenshots are welcome. A rough report is far better than no report, so do not hold one back for
lack of detail.

## Status

**Edward 1.2 is out.** New: map points for multiplayer Clients (copied from the F10 map), the menu
key as a Mosquito Controls entry you can rebind, home / landing / alternate airfields on every map,
and the time to the coast ahead. Download `Edward_Mod_Files.zip` from the
[latest release](https://github.com/Mav87th/Edward-Documentation_and_Feedback/releases/latest).
It is also coming to the [DCS World User Files](https://www.digitalcombatsimulator.com/en/files/).
Windows only.

To install: extract the zip, close DCS, double-click `Install.bat`, then start DCS. The zip
includes `INSTALL_GUIDE.txt`, with the install steps and how to fly Edward in multiplayer. Run
`Install.bat` again after every DCS update or repair.

### Multiplayer

Every pilot who wants Edward installs the mod on their own PC; pilots without the mod can join and
fly as normal. The mod works on any server that allows aircraft data export.

For the D.R. landmark calls, the mission needs one step before it is hosted: someone with the mod
loads it once in single player. The mod then saves it as `<mission>_navpoints.miz`, and the server
hosts that file instead of the original. Joining pilots get the landmarks with the mission.

The mod does this for every mission loaded in single player, so these files appear beside your
missions. They are ordinary missions and can be deleted. Full steps are in `INSTALL_GUIDE.txt`.

### When Edward switches himself off

Edward needs two things from DCS. If either is missing, he does not half-work: he switches himself
off, tells you why when you get into the cockpit, and the `e` menu shows a red ring saying
"Edward disabled" with the reason.

- **Aircraft data.** Edward works when you host a game and when you join one, as long as the server
  allows aircraft data export. Some servers switch it off (the server setting "Allow player
  export"). Edward cannot see your aircraft there, so he is off for that flight. Nothing to fix on
  your side; on another server, or in single player, he works again.
- **Mission scripting.** The installer relaxes DCS's mission scripting so Edward can run in
  missions. A DCS update or repair locks it again. Edward notices, and asks you to close DCS and run
  `Install.bat` again. After that and a DCS restart, Edward works again.

Edward is still being developed; the guides say where something has been
tested less than the rest.
