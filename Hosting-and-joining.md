One player hosts: their save is the shared world, and progress is saved only on their computer. Everyone else joins as a guest. A guest's own saves aren't touched.

Everyone needs a username set (see [[Installing]]) and the same build number.

## Hosting

1. Load any save from the main menu.
2. Press Esc. The SRMP window appears at the top right.
3. Click **Host**.
4. If Windows asks whether to let Slime Rancher through the firewall, allow it.

The game hosts on UDP port 16500. If that port is busy, for example because another copy of the game is hosting on the same computer, it uses the next free port up to 16509. The SRMP window shows which port it got.

![The SRMP window while hosting, showing the port and that friends can join over the internet](images/host-panel-upnp-open.jpg)

It also asks your router to open the port, so friends outside your home network can join. The SRMP window says whether that worked. See [[Playing over the internet|Playing-over-the-internet]].

In build 15251 the SRMP window still has a port box: leave it at `16500`.

The host's save is backed up when hosting starts and every 10 minutes, to `SRMP\Backups\<save name>\` in the game folder. The last 30 copies are kept.

## Joining on the same network

Stay on the main menu and open the SRMP window. Under **Games in the same Network**, click **Refresh**, then click the host's game.

![Games found on the local network](images/srmp-use-join-local-discovery.jpg)

If the game doesn't show up, join by IP address:

1. The host finds their local IP address. On Windows, run `ipconfig` in a command prompt and look for "IPv4 Address". On Linux, run `ip a`. It usually starts with `192.168.` or `10.`.
2. The guest types that address into the SRMP window and clicks **Connect**. There's no port to type: the game looks for the host on ports 16500 to 16509 and joins the one that answers. Typing `address:port` still works.

![Joining by IP address](images/join-by-ip.jpg)

If no game answers within a few seconds, the window says "No game found at" the address. Check the address, and that the host has clicked **Host**.

In build 15251, type the port `16500` as well.

## Playing over the internet

Friends outside your home network can't use the local IP address. See [[Playing over the internet|Playing-over-the-internet]].

## Server codes

The "Join with server code" option doesn't work. Server codes needed Saty's server-code service, which is offline. The SRMP window shows "Server codes currently not available".
