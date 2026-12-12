When you start hosting, calm-coop asks your router to open a port for the game (this uses UPnP). If the host panel says "Friends can join over the internet", you're done. Press **Show public address** and send that address to your friends. They type it into the IP address box and press **Connect**.

If the panel says only people on your home network can join, the router didn't open the port. Usually UPnP is turned off in the router's settings, or the router doesn't support it. You can also have turned it off yourself with the "Open a port on my router" button in the host panel. Either forward the ports by hand, or use Tailscale.

## Forward the ports by hand

1. Find the host computer's local IP address. On Windows, run `ipconfig` in a command prompt and look for "IPv4 Address". It usually starts with 192.168 or 10.
2. Open your router's admin page. The address and login are often printed on a sticker on the router.
3. Add a port forwarding rule: protocol **UDP**, ports **16500 to 16509**, sent to the local IP from step 1.
4. Find your public IP address. The router's status page shows it, often as "WAN IP" or "Internet IP".
5. Send the public address to your friends. They join with it the same way.

The game uses 16500 and moves up to the next free port if 16500 is busy, for example when two copies of the game run on one computer. Forwarding the whole range covers that case.

Some internet providers put many customers behind one shared public address (this is called carrier-grade NAT, or CGNAT). Port forwarding can't work then, because the shared address isn't yours to forward. If your router's WAN IP differs from the address your friends see, or starts with 100.64 to 100.127, use Tailscale instead.

## Use Tailscale

Tailscale connects your computers over a private network, with no router changes.

1. Both players install Tailscale and sign in.
2. Put both computers on the same Tailscale network: invite your friend to yours, or share the host computer with them from the Tailscale admin console.
3. In the Tailscale app on the host computer, copy its Tailscale IP address. It starts with 100.
4. Your friend types that address into the IP address box and presses **Connect**.

ZeroTier and similar virtual LAN tools work the same way: use the address the tool gives the host computer.
