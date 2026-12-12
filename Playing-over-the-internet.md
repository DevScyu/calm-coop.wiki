> [!NOTE]
> Build 15251, the latest release, has no Multiplayer button yet. It uses a grey SRMP window at the top right of the menu instead, and asks for port `16500` when hosting and joining.

A friend outside your home network needs a direct way to reach the host's game. Usually the mod sets that up for you. If it can't, forward a port on your router by hand, or put both computers on a virtual LAN.

## Automatic (UPnP)

When you start hosting, the mod asks your router to open the hosting port, using UPnP. The pause menu's **Multiplayer** screen shows the result:

![The Multiplayer screen after the router opened the port](images/multiplayer-hosting.jpg)

* **"Friends can join over the internet."** It worked. Press **Show public address** and send that address to your friends. They open **Multiplayer > Join by IP address**, enter it and press **Join**.
* **"Your router didn't open the port."** UPnP is turned off in the router's settings, or the router doesn't support it. Use one of the options below.
* **"Opening a port on your router is turned off."** You turned it off with the **Open a port on my router (UPnP)** button in the pause menu's Multiplayer screen before hosting. Turn it back on, or use an option below.

The port stays open for an hour at a time, renewed every 30 minutes while you host, and is closed again when you stop hosting or quit the game.

Build 15251 doesn't do this yet: use one of the options below.

## Use a virtual LAN (Tailscale)

Tailscale connects your computers over a private network.

1. Both players install Tailscale and sign in.
2. Put both computers on the same Tailscale network: invite your friend to yours, or share the host computer with them from the Tailscale admin console.
3. In the Tailscale app on the host computer, copy its Tailscale IP address. It starts with `100.`.
4. The host starts hosting. The guest enters the host's Tailscale address in **Multiplayer > Join by IP address** and presses **Join**.

ZeroTier works the same way: use the address it gives the host computer. Hamachi and Radmin also work, but they limit traffic, which can make players invisible or fall through the map (see [[Troubleshooting]]).

## Forward a port on the router

The game uses UDP ports 16500 to 16509: 16500 normally, and the next free one if 16500 is busy. Forward the whole range to the host computer, then friends join with the host's **public address**.

### Find your router's address

* **Windows:** run `ipconfig` and look for "Default Gateway".
* **Linux:** run `ip route`. The first line reads like "default via 192.168.1.1".
* **Mac:** open **System Settings > Network**, click **Details** next to your network, and look for "Router" under TCP/IP.

![Default Gateway in ipconfig](images/srmp-use-host-portforward-findrouter-windows.jpg)

### Add the rule

1. Type the router's address into your browser's address bar. If it searches instead, put `http://` in front.
2. Log in. The admin login is often printed on a sticker on the router, sometimes next to a separate Wi-Fi password.

![A router login page](images/srmp-use-host-portforward-login.jpg)

3. Find the port forwarding section. It may be called "NAT", "Port Forward" or "Virtual Server". Add a rule:
   * Protocol: **UDP**
   * External and internal ports: **16500 to 16509**
   * IP address: the host computer's local IP address (see [[Hosting and joining|Hosting-and-joining]])
   * Enabled: yes

![Adding a port forwarding rule](images/srmp-use-host-portforward-add.jpg)
![Filling in the rule](images/srmp-use-host-portforward-fill.jpg)

4. Save the rule, then start hosting.

### Join

Your public address is shown on your router's status page, often as "WAN IP" or "Internet IP". A site such as [whatismyipaddress.com](https://whatismyipaddress.com) shows it too. Friends enter it in **Multiplayer > Join by IP address**.

If it doesn't work, check the port is open with a port checker such as [portchecker.co](https://portchecker.co) while you're hosting. Turn off any VPN on the host computer: it changes the public address to one you can't forward.

If UPnP is off on your router, it's safer to leave it off and forward the ports by hand: any program on your network can open ports through UPnP without a password.

## When port forwarding can't work

Some internet providers put many customers behind one shared public address. This is called carrier-grade NAT (CGNAT). You can't forward a port on an address that isn't yours. Signs of it: the WAN address on your router's status page differs from the one whatismyipaddress.com shows, or it starts with `100.64` to `100.127`. Use Tailscale instead.
