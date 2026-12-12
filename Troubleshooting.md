Restart the game on every computer first, especially the first time you play together. That fixes a lot of the problems below.

When reporting a bug, say who was hosting and what each player did, and attach both players' `output_log.txt` if you can.

## Can't connect

Something is blocking the connection. Check that:

* the address is right (for players outside your network, see [[Playing over the internet|Playing-over-the-internet]]). "No game found at" means nothing answered on ports 16500 to 16509 at that address;
* the host allowed Slime Rancher through the Windows firewall, or allows it now under **Windows Security > Firewall > Allow an app through firewall**;
* both players have the same release installed. Different releases can't connect.

## "Version mismatch"

The two players have different releases. Both install the [latest release](https://github.com/DevScyu/calm-coop/releases/latest). The number in the message is the host's join number, so it won't match the "SRMP v" number on the Multiplayer screen.

## "Someone with that UUID already online"

Two players have the same ID, usually because one copied their game folder to the other. Open the `SRMP` folder in the game folder, delete `userdata.json`, and restart the game. A new ID is made.

## "DLC mismatch"

Players need the same DLC turned on. Turn the same DLC on or off for everyone, or open **Manage DLC** on the main menu before hosting or joining. You can also turn the check off: set `"CheckDLC": false` in `SRMP\userdata.json`.

## Missing mod "MonoMod.Utils.GetManagedSizeHelper"

Add this to `SRMP\userdata.json`:

```json
"IgnoredMods": ["MonoMod.Utils.GetManagedSizeHelper"]
```

## Players are invisible, out of sync, or fall through the map

This is usually a slow or limited connection. The mod sends a lot of data, especially while a guest loads in.

* Hamachi and Radmin limit traffic. Turn off their encryption, or switch to Tailscale or port forwarding.
* Let the player with the fastest, most stable connection host.
* Some players report that walking around the map before hosting helps with falling through it.

## The game crashes on startup

The install is probably broken, for example an SRML build mixed with a Standalone build, or two builds installed on top of each other. Delete the `Mods` folder, verify the game files in your launcher (or reinstall the game and delete any leftover files in its folder), then install calm-coop again.

## There's no Multiplayer button

Check the install (see [[Installing]]). Build 15251 has no button: it shows a grey SRMP window at the top right instead, and F4 shows or hides it.

If the Multiplayer button is missing but the mod loaded, press F4 on the main menu for the old SRMP window, and report the bug with your `output_log.txt`.
