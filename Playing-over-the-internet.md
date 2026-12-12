A friend outside your home network needs a direct way to reach the host's game. There are two ways to give them one: open a port on the host's router, or put both computers on a virtual LAN. A virtual LAN needs no router changes and works behind any router, so try it first if port forwarding sounds like a chore.

## Use a virtual LAN (Tailscale)

Tailscale connects your computers over a private network.

1. Both players install Tailscale and sign in.
2. Put both computers on the same Tailscale network: invite your friend to yours, or share the host computer with them from the Tailscale admin console.
3. In the Tailscale app on the host computer, copy its Tailscale IP address. It starts with `100.`.
4. The host starts hosting. The guest types the host's Tailscale address and port `16500` into the SRMP window and clicks **Connect**.

ZeroTier works the same way: use the address it gives the host computer. Hamachi and Radmin also work, but they limit traffic, which can make players invisible or fall through the map (see [[Troubleshooting]]).

## Forward a port on the router

The game uses UDP port 16500. Forward it to the host computer, then friends join with the host's **public address**.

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
   * External port and internal port: **16500** (to cover later builds, forward **16500 to 16509**)
   * IP address: the host computer's local IP address (see [[Hosting and joining|Hosting-and-joining]])
   * Enabled: yes

![Adding a port forwarding rule](images/srmp-use-host-portforward-add.jpg)
![Filling in the rule](images/srmp-use-host-portforward-fill.jpg)

4. Save the rule, then start hosting.

### Join

Your public address is shown on your router's status page, often as "WAN IP" or "Internet IP". A site such as [whatismyipaddress.com](https://whatismyipaddress.com) shows it too. Friends type it and port `16500` into the SRMP window.

![Joining with a public address](images/srmp-use-join-public-ip.jpg)

If it doesn't work, check the port is open with a port checker such as [portchecker.co](https://portchecker.co) while you're hosting. Turn off any VPN on the host computer: it changes the public address to one you can't forward.

### Opening the port with UPnP instead

If UPnP is on in your router, a program can open the port for you, with no router login. [PortMapper](https://github.com/kaklakariada/portmapper/releases) does this (it needs Java).

1. Turn off any VPN. Run PortMapper and click **Connect** in the Router box. When it works, "External address" and "Internal address" show IP addresses. If not, try another "UPnP library" under **PortMapper Settings** (not the dummy one). If none work, UPnP is off in your router.
2. Click **Create** under "Port mapping presets". Give it a description, tick **Use local host**, click **Add** and set protocol UDP with internal and external port `16500`. Click **Save**, then **Use**.
3. Start hosting. Friends join with your external address and port `16500`.

![Connecting PortMapper to the router](images/srmp-use-portmapper-connect.jpg)
![Creating the mapping](images/srmp-use-portmapper-mapping.jpg)

Most routers drop these mappings when they restart. If UPnP is off on your router, it's safer to leave it off and forward the port by hand: any program on your network can open ports through UPnP without a password.

## When port forwarding can't work

Some internet providers put many customers behind one shared public address. This is called carrier-grade NAT (CGNAT). You can't forward a port on an address that isn't yours. Signs of it: the WAN address on your router's status page differs from the one whatismyipaddress.com shows, or it starts with `100.64` to `100.127`. Use Tailscale instead.

## Coming in the next build

The next calm-coop build opens the port for you through UPnP when you host, and guests only need the host's IP address, with no port. The host panel then says "Friends can join over the internet" and has a button to show your public address. If it says only people on your home network can join, the router didn't open the port: use one of the options above. That build uses ports 16500 to 16509.
