# My GTA San Andreas mod set

This is my custom mod set for GTA San Andreas, the way in which I play the game. With it, you can walk into buildings without a loading screen, play in HDR, and aim and move better. It also contains many small fixes, so that large mods by other people work together without crashes.

**The largest part is [Walk-in Rooms](https://github.com/Jorl17/gtasa-walk-in-rooms):** 219 buildings that you can walk into, with people who live and work there. [See the list of places](https://github.com/Jorl17/gtasa-walk-in-rooms/blob/main/PLACES.md).

Each part is a separate repository, and you can use most of them alone. The mods by other people are not here, because they belong to their authors. Each part lists the mods that it needs, with their versions and links.

## What you need

- GTA San Andreas **1.0 US** (`gta_sa.exe`). If you have the Steam or the Rockstar version, downgrade it to 1.0 US first.
- [Mod Loader](https://github.com/thelink2012/modloader) and an [ASI loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader).
- The mods that the part lists.
- [llvm-mingw](https://github.com/mstorsjo/llvm-mingw) to build the add-ons, and [Python 3](https://www.python.org) for a few parts. There are no finished files to download yet.

## Install

1. Choose a part from the lists below and open the page.
2. Follow the steps under "Install" there. For most parts, you build the add-on with one command and copy it into a new folder in `modloader`.
3. Start the game. Most parts write a log file next to the add-on, which shows whether it works.

To remove a part, delete the folder.

To get the source of all parts at once:

    git clone --recurse-submodules https://github.com/Jorl17/gtasa-mods.git

I normally install my whole game with [App Recipes](https://github.com/Jorl17/app-recipes), my personal installer, which builds a modded game from a recipe. You do not need it.

## The parts

### Rooms and places

| Part | What it does |
|---|---|
| [**Walk-in Rooms**](https://github.com/Jorl17/gtasa-walk-in-rooms) | Lets you walk into 219 buildings without a loading screen. |
| [Building Marks](https://github.com/Jorl17/gtasa-building-marks) | Shows faint marks on the minimap and the map for the buildings of [Walk-in Rooms](https://github.com/Jorl17/gtasa-walk-in-rooms). |
| [Dry Rooms](https://github.com/Jorl17/gtasa-dry-rooms) | Stops the rain and the puddles inside rooms that are part of the map, with [Proper Shaders](https://www.patreon.com/djjr). |
| [Door Guard](https://github.com/Jorl17/gtasa-door-guard) | Fixes a bug in which CJ goes through a door and ends up in an empty world. |
| [Interiors Patch](https://github.com/Jorl17/gtasa-interiors-patch) | Lets you use [Open San Andreas](https://libertycity.net/files/gta-san-andreas/97979-open-san-andreas-interiors-in-the-style.html), [Enterable Hidden Interiors Repatched](https://libertycity.net/files/gta-san-andreas/222241-enterable-hidden-interiors-repatched.html), [RoSA Evolved](https://www.patreon.com/jessica_natalia) and [SA-TrafficEnhanced](https://www.nexusmods.com/gtasanandreas/mods/3115) together. |
| [Map Icons](https://github.com/Jorl17/gtasa-map-icons) | Shows icons on the radar and the map at places that you choose, without changing your saves. |
| [Christmas](https://github.com/Jorl17/gtasa-christmas) | Switches the Christmas decorations of [Open San Andreas](https://libertycity.net/files/gta-san-andreas/97979-open-san-andreas-interiors-in-the-style.html) off and on. |
| [Mirror Clip](https://github.com/Jorl17/gtasa-mirror-clip) | Repairs the mirrors of [Open San Andreas](https://libertycity.net/files/gta-san-andreas/97979-open-san-andreas-interiors-in-the-style.html) when you use the reversed depth of [Proper Shaders](https://www.patreon.com/djjr). |

### CJ, weapons and controls

| Part | What it does |
|---|---|
| [Weapon Reach](https://github.com/Jorl17/gtasa-weapon-reach) | CJ takes his guns from his back or hip with his hand and puts them back. |
| [Strap Models](https://github.com/Jorl17/gtasa-strap-models) | Gives the straps and guns of [Weapons on Straps](https://libertycity.net/files/gta-san-andreas/250956-weapons-on-straps-and-in-holster-on-cj.html) the right light and shadow with [Proper Shaders](https://www.patreon.com/djjr). |
| [Movement Speed](https://github.com/Jorl17/gtasa-movement-speed) | Gives CJ his original running and sprinting speed back when you use [Dynamic Locomotion](https://www.patreon.com/c/MrRealistic). |
| [Thin Fences](https://github.com/Jorl17/gtasa-thin-fences) | Improves climbing and jumping with [Dynamic Locomotion](https://www.patreon.com/c/MrRealistic), for example at thin fences and flat roofs. |
| [Lock-On Aim](https://github.com/Jorl17/gtasa-lock-on-aim) | Lets you move the aim around a locked target with the right stick, as in GTA V. |
| [Save Anywhere](https://github.com/Jorl17/gtasa-save-anywhere) | Opens the save menu anywhere outdoors when you hold L3 and R3. |
| [Rifle Flash](https://github.com/Jorl17/gtasa-rifle-flash) | Repairs the muzzle flash of the country rifle in [RoSA Evolved](https://www.patreon.com/jessica_natalia). |

### Cars, people and traffic

| Part | What it does |
|---|---|
| [Birds Support](https://github.com/Jorl17/gtasa-birds-support) | Lets you use [Project Birds](https://www.patreon.com/c/MrRealistic) without [MoonSDK](https://www.patreon.com/c/MrRealistic) and [MoonAdditions](https://github.com/THE-FYP/MoonAdditions). |
| [Car Parts](https://github.com/Jorl17/gtasa-car-parts) | Adds more parts at TransFender for 24 cars that had few or none. |
| [Deformation Guard](https://github.com/Jorl17/gtasa-deformation-guard) | Removes false dents from cars and limits how small they can get, with [Proper Vehicle Damage](https://www.patreon.com/jessica_natalia). |
| [Nitro Refill](https://github.com/Jorl17/gtasa-nitro-refill) | Nitro never runs out. You can use every shot that you bought at once, one comes back every 5 minutes, and a bar shows how many are left. |
| [Ped Density](https://github.com/Jorl17/gtasa-ped-density) | Keeps the crowd of [Proper Ped Density](https://www.patreon.com/jessica_natalia/posts/proper-ped-179264324) out of cutscenes, and spreads the people outside the cities. |
| [Scene Traffic](https://github.com/Jorl17/gtasa-scene-traffic) | Keeps the cars of [SA-TrafficEnhanced](https://www.nexusmods.com/gtasanandreas/mods/3115) out of cutscenes, and makes the traffic fit the place and the hour. |
| [Jolt Shots](https://github.com/Jorl17/gtasa-jolt-shots) | Shots and punches also hit people who are falling or lying down with [Jolt Physics](https://www.patreon.com/MrRealistic/posts/gta-trilogy-jolt-173433395). |
| [Jolt Birds](https://github.com/Jorl17/gtasa-jolt-birds) | The birds of [Project Birds](https://www.patreon.com/c/MrRealistic) no longer fall dead from the sky with [Jolt Physics](https://www.patreon.com/MrRealistic/posts/gta-trilogy-jolt-173433395). |

### Picture and sound

| Part | What it does |
|---|---|
| [HDR Output](https://github.com/Jorl17/gtasa-hdr-output) | Shows the game in HDR on an HDR screen, with [Proper Shaders](https://www.patreon.com/djjr). |
| [Proper Shaders Filters](https://github.com/Jorl17/gtasa-proper-filters) | Adds 14 colour filters to [Proper Shaders](https://www.patreon.com/djjr). |
| [Proper NR Bridge](https://github.com/Jorl17/gtasa-proper-nr-bridge) | The small DLL that [Proper Shaders](https://www.patreon.com/djjr) needs for [NVIDIA DLSS](https://www.nvidia.com/en-us/geforce/technologies/dlss/) 5 Neural Rendering. |
| [Ghost Arms Fix](https://github.com/Jorl17/gtasa-ghost-arms) | Removes the faint second pair of arms around characters in cutscenes with [Proper Shaders](https://www.patreon.com/djjr). |
| [Shader Preparation](https://github.com/Jorl17/gtasa-shader-prep) | Makes the short pauses go away that happen when something is drawn for the first time. |
| [Radio Boost](https://github.com/Jorl17/gtasa-radio-boost) | Makes the radio louder than the maximum of the game, without distortion. |
| [Sound Axes](https://github.com/Jorl17/gtasa-sound-axes) | Fixes the direction and distance of sounds when several mods play 3D sound. |
| [Beat Sync](https://github.com/Jorl17/gtasa-beat-sync) | Fixes the timing of the first moves in the lowrider and dance contests. |
| [Cutscene Start](https://github.com/Jorl17/gtasa-cutscene-start) | A cutscene waits until the game runs smoothly, so you do not miss the beginning. |

### Crashes, saves and speed

| Part | What it does |
|---|---|
| [Script Guard](https://github.com/Jorl17/gtasa-script-guard) | Prevents crashes when a script uses a person, car or object that no longer exists. |
| [Animation Guard](https://github.com/Jorl17/gtasa-anim-guard) | No more crash when the last animation of a person or an object is removed. |
| [Shader Guard](https://github.com/Jorl17/gtasa-shader-guard) | Fixes a crash in `d3dx9_43.dll` once the game uses more than 2 GB of memory. |
| [Texture Guard](https://github.com/Jorl17/gtasa-texture-guard) | Fixes a crash at `0x7FDCFC` with [Proper Shaders](https://www.patreon.com/djjr) and [Weapons on Straps](https://libertycity.net/files/gta-san-andreas/250956-weapons-on-straps-and-in-holster-on-cj.html). |
| [Grass Guard](https://github.com/Jorl17/gtasa-grass-guard) | Fixes a crash in the grass of [Proper Shaders](https://www.patreon.com/djjr) shortly after you load a game. |
| [File Guard](https://github.com/Jorl17/gtasa-file-guard) | No more crash when a file of the game cannot be opened for a moment. |
| [Saved Resolution](https://github.com/Jorl17/gtasa-saved-resolution) | Keeps your resolution when the list of resolutions in Windows changes, so the game still starts. |
| [Save Slot](https://github.com/Jorl17/gtasa-save-slot) | Protects saves: the data of scripts goes to the right save, the game does not save during a mission, and icons of houses are not saved twice. |
| [Explosion List](https://github.com/Jorl17/gtasa-explosion-list) | Makes explosion effects work again with a higher limit in [Open Limit Adjuster](https://github.com/GTAmodding/III.VC.SA.LimitAdjuster). |
| [MoonLoader Device](https://github.com/Jorl17/gtasa-moonloader-device) | Lets you use [MoonLoader](https://www.blast.hk/moonloader/) together with the upscaler of [Proper Shaders](https://www.patreon.com/djjr). |
| [Fast Settings](https://github.com/Jorl17/gtasa-fast-settings) | Makes the game start faster with [Open San Andreas](https://libertycity.net/files/gta-san-andreas/97979-open-san-andreas-interiors-in-the-style.html). |

### Settings and tools

| Part | What it does |
|---|---|
| [Settings Menu](https://github.com/Jorl17/gtasa-settings-menu) | Adds a page with the settings of my add-ons to the F10 menu of [SleekConfig](https://github.com/pedrolecio/SleekConfig). |
| [Freeze Frame](https://github.com/Jorl17/gtasa-freeze-frame) | Freezes the world with a key, so you can compare graphics settings on one scene. |
| [Mod Patches](https://github.com/Jorl17/gtasa-mod-patches) | For modders: applies changes to other mods in memory, so their files stay as they are. It cannot be installed without files from those mods. |
| [Recorder](https://github.com/Jorl17/gtasa-recorder) | For modders: writes down each second what the game does, to find the cause of slow moments and crashes. |
| [Anim Watch](https://github.com/Jorl17/gtasa-anim-watch) | For modders: logs which animation files are loaded and unloaded, to find the cause of crashes. |

## Changed mods of other people

I changed one mod whose licence allows it: [Alek's DualSense SA](https://github.com/Alexgg1014/aleks-dualsense-sa) by Alexgg1014, under the MIT licence. [My version](https://github.com/Jorl17/aleks-dualsense-sa) adds haptics over Bluetooth, the vehicle controls of the Definitive Edition, controls for shooting from a car, and L1 and R1 for the rudders of aircraft.

Mods without a free licence are changed only in memory while the game runs, with [Mod Patches](https://github.com/Jorl17/gtasa-mod-patches).

## Licence

GNU General Public License, version 3, see [LICENSE](LICENSE). GTA San Andreas belongs to Rockstar Games, and the other mods belong to their authors. This project has no connection to them.
