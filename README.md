# Weather Effects Overhaul

![Weather Effects Overhaul](images/banner.png)

Working wipers, rain, snow and mud on the windshield, and weather that changes by itself in SnowRunner. Your game files are not changed.

![Timelapse: snow clears up and turns to rain](images/snow_to_rain.gif)

- The wipers work on all 120 trucks in the game, in the cab and from outside. They work on many modded trucks too, see Modded trucks below.
- Raindrops run down the glass, and hard rain blurs the view until the wipers pass. Snow settles on the glass.
- Spinning tyres and driving into mud or water splash the glass, with anything from thick lumps to thin brown water. The glass gets dirty with the truck. Hold the washer to clean it: a tap only smears the mud.
- As an option, automatic wipers: they wipe when the glass needs it, and take mud off without the washer.
- The weather changes by itself on any map: clear, cloudy, fog, and rain or snow from light to a downpour or a blizzard. Clouds come before the rain and clear after it. It rains on green maps, now and then it snows, and it snows on snowy ones.
- Rain wets the truck and snow settles on it. On maps without snow, it covers trucks, trees and the ground for a short time and then melts.
- Raindrops and snowflakes in the air are finer and move with the wind.
- Ruts fill with water the longer it rains, and puddles form on level ground. They mirror what's around them, splash under the wheels and dry up after the rain.
- As an option, mud gets stickier the longer it rains.

![Water in the ruts and puddles in the rain](images/ruts_and_puddles.gif)

![Wipers in heavy rain, seen from the cab](images/heavy_rain_wipers.gif)

![Snow on the windshield, and the wipers clear it](images/snow_wipers.gif)

![Mud lands on the windshield, then the washer and the wipers clean it](images/mud_spray_and_clean.gif)

## Keys

| What | Keyboard | Controller |
|---|---|---|
| Wipers: off, slow, fast, off | Numpad 1 | D-pad left + LB |
| Windshield washer, tap or hold | Numpad 3 | none |

You can change them in MODS. The wipers and the washer need the engine running, and the wipers turn off with it.

On a PlayStation controller, D-pad left is the game's engine button, so the wipers have no button at first. Choose one in MODS.

## Settings

They are under **MODS**, in the main menu or the in-game Settings.

| Setting | Default | What it does |
|---|---|---|
| Mud on the windshield | Medium | How much mud lands on the windshield: Off, Low, Medium, High, Maximum or Crazy |
| Rain on the mirrors | On | Rain and snow land on the mirrors too |
| Automatic wipers | Off | With the Wipers key at off, the wipers wipe when the glass needs it. They clean mud by themselves and the washer does nothing |
| Washer fluid | On | On: the wipers smear mud and the washer cleans it off. Off: the wipers clean mud by themselves and the washer does nothing |
| Wipe after washing | On | When you let go of the washer key, the wipers wipe twice |
| Weather on the truck | On | Rain wets the rest of the truck and snow settles on it. Also the snow on maps without snow. Snow on the ground needs Finer rain and snow on |
| Weather | Changes by itself | A few minutes of each kind, on any map. As the map has it: the game's own weather, with its own fog and light |
| Weather duration | 1x | How long each kind of weather lasts, 0.5x to 16x. 1x is a few minutes. Only used with Weather on Changes by itself |
| Random weather in main menu | On | A random weather and time of day each time the main menu opens. Off: the game's own weather there |
| Changing rain | On | The map's own rain gets lighter and heavier, up to a downpour. With Weather on Changes by itself, rain always does this |
| Finer rain and snow | On | Finer raindrops and snowflakes in the air, in place of the game's |
| Stickier mud in rain | Off | Mud gets stickier the longer it rains, and dries when the rain stops. It slows the truck down and the tyres grip less in it |
| Water in ruts | On | Deep ruts fill with water the longer it rains, and dry up when the rain stops. Needs Finer rain and snow |
| Puddles | On | Rain makes puddles on level ground, most of all on concrete and asphalt. Needs Finer rain and snow |
| Water reflections | On | The water in ruts and puddles mirrors what's around it. Turn it off if rain slows the game down |
| Rain splashes | Normal | How far from you raindrops splash on the ground. Lower it if rain slows the game down |
| Test keys | Off | For testing: keys that change the weather while you drive, see below |

**Test keys:** F8 is the next weather and Shift+F8 the one before. F6 is another sky, F7 makes changes fast, F9 puts mud on the glass and then cleans it, and
F10 soaks the ground. A line at the bottom of the screen says what's on. It hides with the game's HUD.

## Modded trucks

The mod looks at a modded truck's model while it loads and finds the windshield and the wipers by itself. If it isn't sure what the wipers are, they stay still, and rain, snow and mud still land on the glass.

If you make trucks, this helps the mod find them. No bones or animations are needed.

- Name the windshield seen from the cab `_windshield`.
- Put `wiper` in the name of the wipers' object. One object for all of them is fine.
- Keep the wipers as separate geometry that shares no vertices with the cab.
- Model them at rest: at the edge of the glass, with the blades lying on it.
- 4 wipers at most.

If a truck's wipers don't move, send me a link to the truck and `sr_wipers.log` from `Documents\My Games\SnowRunner`.

## With other mods

- **Other weather mods:** set Weather to As the map has it, and turn off Changing rain and Finer rain and snow. Then the other mod decides the rain, and
  the glass and the wipers still work.
- **Next Gen Gameplay:** works with it. Its Tire Inflation mod changes how tyres grip in mud, and Stickier mud in rain adds to that.
- **[Gearbox Overhaul](https://github.com/skoinks/gearbox-overhaul):** works with it.

## Requirements

- SnowRunner on PC, Steam or Epic, the current version. With another version the mod stays off and says so. The Microsoft Store version (Xbox app, Game Pass) is not supported.
- [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader), 64-bit, as `dinput8.dll` in `SnowRunner\Sources\Bin`.

Sideloader, the mod loader, is included.

## Install

1. Close the game.
2. Download the zip from Releases.
3. Copy its `scripts` folder into `SnowRunner\Sources\Bin`.
4. Start the game. **MODS** in the main menu has the settings and the keys.

It also installs through Spotter Launcher: add [Sideloader](https://github.com/skoinks/sideloader) there too. The `.modinfo.json` and `.banner.png` files in the zip are for it.

On Linux or a Steam Deck, Proton doesn't load `dinput8.dll` by itself. In Steam, set the game's launch options to:

```
WINEDLLOVERRIDES="dinput8=n,b" %command%
```

To update, copy the new `scripts` folder over the old one.

`srloader.asi` is the same file in all my mods, so replace the one you have. The newest version is always on the
[Sideloader page](https://github.com/skoinks/sideloader/releases/latest).

To uninstall, delete `scripts\srmods\wipers.srmod` and `scripts\sr_wipers.asi`. If you have no other Sideloader mods, delete `scripts\srloader.asi` too.

## Known limits

- On trucks from other mods, blades that are one piece with the cab stay still. If the mod can't find the windshield, there's no rain on it.
- Only the truck you're in uses its wipers.
- Only the truck you're in moves the water in ruts and puddles.
- Snowfall leaves no water in ruts and no puddles.
- Co-op is untested.

## Languages

The mod follows the game's language: English, Brazilian Portuguese, Chinese (Simplified and Traditional), Czech, French, German, Italian, Japanese, Korean, Polish and Spanish.

The translations are made by AI, and corrections are welcome. The texts are in [translations](translations): open an issue here or leave a
comment on mod.io with the better wording.

## Problems

- **No MODS entry in the main menu:** check that `dinput8.dll` is next to `SnowRunner.exe`, and `srloader.asi` is in
  `Sources\Bin\scripts`.
- **The wipers don't move:** check that `sr_wipers.asi` is in `Sources\Bin\scripts` too. If it is, `sr_wipers.log` says what went wrong.
- **Rain slows the game down:** set Rain splashes to Close and turn off Water reflections.

Report problems in Issues and attach `srloader.log` and `sr_wipers.log` from `Documents\My Games\SnowRunner`.

## My other mods

- [Gearbox Overhaul](https://github.com/skoinks/gearbox-overhaul): real gear shifters
- [Overdue Maintenance](https://github.com/skoinks/overdue-maintenance): QoL and bugfix pack for SnowRunner
- [Gauges Overhaul](https://github.com/skoinks/exterior-gauges): the truck's own dials in the outside view
- [Immersive Minimap and GPS](https://github.com/skoinks/immersive-minimap-and-gps): a minimap in the corner and a GPS on the dash
- [Tank Tracks](https://github.com/skoinks/tank-tracks): tracked vehicles
- [Sideloader](https://github.com/skoinks/sideloader): the mod loader, included in the zip

## Credits

- [joeyduquebec](https://mod.io/g/snowrunner/u/joeyduquebec): tested the wipers of every truck in the game, from inside and outside
- [Globalhacker](https://mod.io/g/snowrunner/u/wwwglobalhackerru): testing on many modded trucks, and ideas for the mud
- СатИра: testing

## Terms

Free to use. Please don't reupload or modify it. The source code is not included.
