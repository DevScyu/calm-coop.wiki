> [!NOTE]
> Build 15251, the latest release, has no Multiplayer button yet. It uses a grey SRMP window at the top right of the menu instead, and asks for port `16500` when hosting and joining.
> It also loses a guest's vacpack when they leave and rejoin.

One player hosts: their save is the shared world, and progress is saved only on their computer. Everyone else joins as a guest. A guest's own saves aren't touched.

Everything here is in the **Multiplayer** screen: on the main menu it's the button under **Load**, and in a game it's in the pause menu. It works with a controller.

![The Multiplayer screen on the main menu](images/multiplayer-home.jpg)

Both players need the same release. The bottom of the Multiplayer screen shows the build you have, for example "SRMP v15251", but a later release can have the same build number and still not join an earlier one.

## Your name

You get a name like "Rancher1234" the first time. To change it, open **Multiplayer > Change name**. Names start with a letter or `_` and use only letters, numbers and `_`. With a controller, pick letters on the keyboard; with a keyboard, just type.

![Changing the name with a controller](images/multiplayer-name.jpg)

## Hosting

From the main menu, open **Multiplayer > Host a game** and pick a save. It loads and starts hosting.

Or, in a game you've already loaded, press Esc, open **Multiplayer** and press **Host this game**.

If Windows asks whether to let Slime Rancher through the firewall, allow it.

![The Multiplayer screen while hosting](images/multiplayer-hosting.jpg)

The game hosts on UDP port 16500. If that port is busy, for example because another copy of the game is hosting on the same computer, it uses the next free port up to 16509. The screen shows which port it got.

It also asks your router to open the port, so friends outside your home network can join. The screen says whether that worked. See [[Playing over the internet|Playing-over-the-internet]].

While hosting, the pause menu's Multiplayer screen lists who has joined. **Kick** removes a player, and **Stop hosting** sends everyone else back to the main menu. Both ask you to hold the confirm button.

The host's save is backed up when hosting starts and every 10 minutes, to `SRMP\Backups\<save name>\` in the game folder. The last 30 copies are kept.

## Joining on the same network

On the main menu, open **Multiplayer**. Games on your network are listed under **Games on your network**: press one to join. If the host started after you opened the screen, press **Search again**.

If the game doesn't show up, join by IP address:

1. The host finds their local IP address. On Windows, run `ipconfig` in a command prompt and look for "IPv4 Address". On Linux, run `ip a`. It usually starts with `192.168.` or `10.`.
2. The guest opens **Multiplayer > Join by IP address**, enters that address and presses **Join**. With a controller, left and right change each number and A moves to the next one. With a keyboard, type it into the box. There's no port to enter: the game looks for the host on ports 16500 to 16509 and joins the one that answers. Typing `address:port` still works.

![Joining by IP address](images/multiplayer-join.jpg)

If no game answers within a few seconds, you get "No game found at" the address. Check the address, and that the host has started hosting.

Games you've joined are listed under **Recent games**, so next time it's one press.

To leave a game as a guest, press Esc, open **Multiplayer** and press **Leave game**.

## What a guest keeps

The host's save remembers each guest separately. When you rejoin the same host's world, even after the host has restarted the game, you get back:

* what was in your vacpack
* where you were standing

Money, upgrades, keys and the map belong to the shared world, so every player has the same ones. Nothing from the host's world is written into your own saves.

## Playing over the internet

Friends outside your home network can't use the local IP address. See [[Playing over the internet|Playing-over-the-internet]].

## Server codes

Joining with a server code doesn't work. Server codes needed Saty's server-code service, which is offline.
