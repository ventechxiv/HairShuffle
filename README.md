# Hair Shuffle

A Dalamud plugin that changes your hair color to a random one through Glamourer, on a timer you set.

## Install

1. In game, type `/xlsettings` and open the **Experimental** tab.
2. Under **Custom Plugin Repositories**, paste this URL, tick **Enabled**, and click **Save**:
   ```
   https://raw.githubusercontent.com/ventechxiv/HairShuffle/main/repo.json
   ```
3. Type `/xlplugins`, search for **Hair Shuffle**, and install it.

You also need [Glamourer](https://github.com/Ottermandias/Glamourer) installed.

## Releasing a new version (maintainer notes)

1. Bump `<Version>` in `HairShuffle.csproj` and run `dotnet build -c Release`.
2. In `repo.json`, update `AssemblyVersion`, `TestingAssemblyVersion`, `LastUpdate` (Unix time), and the three download links to the new tag.
3. Commit and push. Do this before step 4, or the release tag points at the previous commit.
4. Create a release whose tag matches the version, with `bin\Release\HairShuffle\latest.zip` attached:
   `gh release create v1.0.2.0 bin\Release\HairShuffle\latest.zip --title "Hair Shuffle 1.0.2.0"`

The install link starts pointing at the new download as soon as step 3 is pushed, so do step 4 right away.

## Build from source

1. Install the .NET 10 SDK (`winget install Microsoft.DotNet.SDK.10`).
2. Run XIVLauncher with Dalamud at least once so `%APPDATA%\XIVLauncher\addon\Hooks\dev` exists.
3. Run `dotnet build -c Release` in this folder.

## Install a local build (dev plugin)

1. In game, open `/xlsettings` > Experimental > Dev Plugin Locations.
2. Add the full path to `bin\Release\HairShuffle.dll` and save.
3. Open `/xlplugins` > Dev Tools > Installed Dev Plugins and enable Hair Shuffle.

## Use

- `/hairshuffle`: open settings
- `/hairshuffle now`: change hair now
- `/hairshuffle on` / `off`: turn the timer on or off

Settings:
- **Interval**: each wait is a random length between Min and Max minutes. Make them equal for a fixed interval.
- **Active hours**: only change between certain hours of your PC's local time.
- **Color source**: *Game palette* picks one of the character creator swatches. *Any color* uses Glamourer's advanced hair dye and picks any color, with saturation and brightness limits.
- **Highlights**: also randomize the highlights color. This only shows if highlights are on for your character.

Only your hair color (and highlights color, if turned on) is applied. Your gear and the rest of your appearance are never touched. To undo, use Glamourer's revert button.
If Glamourer's "revert manual changes on zone change" setting is on, your hair goes back to normal each time you zone, until the next timed change.
**GPose:** the settings window stays open in GPose, and "Change now" and the timer change your GPose character's hair instead. That change only lasts for that GPose session; your normal character isn't affected.
If Glamourer can't be reached, you get one chat error and the plugin keeps retrying quietly, waiting longer each time (up to 10 minutes).
If you switch from *Any color* back to *Game palette* and the hair or highlights color stops changing, open Glamourer, select your character in the **Actors** tab, and click **Revert State** once. *Any color* marks the hair dyes as manual, and Glamourer then keeps them instead of using the palette. Re-apply any design you were wearing afterwards. Users updating from 1.0.0 may need to do this once too.
