One player hosts: their save is the shared world, and progress is saved only on their computer. Everyone else joins as a guest. A guest's own saves aren't touched.

Everyone needs a username set (see [[Installing]]) and the same build number.

## Hosting

1. Load any save from the main menu.
2. Press Esc. The SRMP window appears at the top right.
3. Leave the port at `16500` and click **Host**.
4. If Windows asks whether to let Slime Rancher through the firewall, allow it.

![The SRMP window in the pause menu, ready to host](images/srmp-use-host.jpg)

The host's save is backed up when hosting starts and every 10 minutes, to `SRMP\Backups\<save name>\` in the game folder. The last 30 copies are kept.

## Joining on the same network

Stay on the main menu and open the SRMP window. Under **Games in the same Network**, click **Refresh**, then click the host's game.

![Games found on the local network](images/srmp-use-join-local-discovery.jpg)

If the game doesn't show up, join by IP address:

1. The host finds their local IP address. On Windows, run `ipconfig` in a command prompt and look for "IPv4 Address". On Linux, run `ip a`. It usually starts with `192.168.` or `10.`.
2. The guest types that address and port `16500` into the SRMP window and clicks **Connect**.

![Joining by IP address](images/srmp-use-join-local-ip.jpg)

## Playing over the internet

Friends outside your home network can't use the local IP address. See [[Playing over the internet|Playing-over-the-internet]].

## Server codes

The "Join with server code" option doesn't work. Server codes needed Saty's server-code service, which is offline. The SRMP window shows "Server codes currently not available".
