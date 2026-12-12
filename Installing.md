calm-coop is a Standalone mod: it loads without a mod loader. Don't install it on top of SRML or another SRMP build. Start from a clean copy of the game if you had an older SRMP installed (see [[Troubleshooting]]).

## 1. Download

Download the zip from the [latest release](https://github.com/DevScyu/calm-coop/releases/latest). Get it only from there. Releases are not on itch.io or Discord.

## 2. Find the game folder

The game folder is the one that contains a folder called `SlimeRancher_Data`.

![The game folder, with SlimeRancher_Data inside it](images/srmp-install-identify-gid.jpg)

**Steam:** in your library, right-click Slime Rancher, then choose **Manage > Browse local files**.

![Browse local files in Steam](images/srmp-install-locate-gid-steam.png)

**Epic Games:** games don't install to a fixed place. Start installing another game to see the default install folder, then cancel and look there. You can also check where the Slime Rancher desktop shortcut points.

**GOG:** games install to a "GOG Games" folder by default. Its location depends on the `HOME` environment variable: run `echo %HOME%` in a command prompt to see it.

## 3. Install

1. Close Slime Rancher.
2. Copy the zip into the game folder itself, not into `SlimeRancher_Data`.
3. Extract it there. When asked whether to replace a file in `SlimeRancher_Data`, choose yes. If you aren't asked, you extracted into the wrong folder, or the zip put everything inside an extra folder: move its contents up a level.

This replaces one game file and adds a `Mods` folder. Don't put other mods in `Mods`.

## 4. Check it works

Start the game. On Windows a black console window also opens and may take focus; the game is still running behind it. The main menu has a new **Multiplayer** button under **Load**. Build 15251 shows a grey **SRMP** window at the top right instead.

You get a name like "Rancher1234". To pick your own, open **Multiplayer > Change name**. It's the name other players see.

## Linux

Get the game running without the mod first: on Steam use Proton, and for Epic or GOG use Lutris or Heroic Games Launcher. Then install exactly as above. If text in the mod's menus is missing, install the Microsoft Arial font.

![Extracting the zip into the game folder on Linux](images/srmp-install-big-linux.jpg)

## Mac

The tested route is the Windows version of the game under Whisky, which runs Windows programs on a Mac:

1. Install [Whisky](https://github.com/Whisky-App/Whisky).
2. Install Steam inside Whisky, then install Slime Rancher from that Steam.
3. Make sure the game runs, then install the mod as above. Copy and paste the zip into the game folder; dragging files in may not work.

If text in the mod's menus is missing, install the Microsoft Arial font inside Whisky.

## Uninstalling

Delete the `Mods` folder. Then restore the replaced game file: in Steam, open **Properties > Installed Files** and click **Verify integrity of game files**.
