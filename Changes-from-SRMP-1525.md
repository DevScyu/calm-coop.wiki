What calm-coop changes compared with SRMP 1525, the version it was forked from.

* When the guest quits, the host's world stays intact. Before, the host deleted every slime and object.
* Slimes make plorts when the other player feeds them. Before, the food was eaten and nothing came out.
* Both players see a slime eat: the bite, the chomp face, the chomp sound, digesting and the plort sound. Slime faces such as alarm and wince match on both screens. Before, the other player saw only a puff of particles.
* Both players see a slime's mood: the hungry face while it chases food, a hunter's cloak with its sound, a rock slime rolling and a slime wiggling before a pounce. A slime that turns feral gets one aura. Before, it could get a second that never went away.
* A boom slime explodes once, at the same moment for both players, and the blast hurts and pushes anyone standing near it. Rad auras grow and shrink on both screens together, and a feral stomp knocks back a nearby player. Before, each player's copy of the slime ran its own timer.
* A tarr slime's tentacle and a tangle slime's vine reach for the same chicken or food on both screens, and whoever owns the grabbed thing does the pulling. Dervish tornados and whirlwinds show on both screens and carry the items each player owns. Crystal slime spikes land in the same places for both players, and a player who touches one gets hurt. Before, each player's copy of the slime made its own tentacle, vine, whirlwind or spikes.
* Slimes, other things the other player owns and the other player's character are drawn about a fifth of a second behind, so they move at the speed they really moved. A lag spike or a late packet no longer makes them jump ahead. Turning and where they point the vacpack stay smooth too. Before, they lurched when packets arrived in a bunch.
* Slimes the other player owns make their jump sound when they hop, and splat when they land or are shot against a wall hard: the decal and the sound, plus a wince on a very hard hit. Before, their hops were silent and they never splatted on your screen.
* Drones no longer get stuck or freeze in mid-air. Only the drone's owner runs it, and a watchdog restarts a drone that stalls.
* Drones and water turrets the other player owns are drawn about a fifth of a second behind too, so a lag spike no longer makes them jump or speed up. When the player who owns an area walks away, the other player takes over its drones and turrets without a jump. Turrets send their turning ten times a second instead of every frame.
* Personal and plot upgrades are re-sent every one to two minutes, so an upgrade lost to a dropped packet arrives later.
* Gordos eat food that nobody owns.
* The host's save is backed up when hosting starts and every 10 minutes, to `SRMP\Backups\<save name>\`. The last 30 copies are kept.
* The host's save keeps each guest's vacpack, so a guest gets back what was in it when they rejoin, even after the host restarts. Before, a guest who left and rejoined found it empty. A vacpack that build 15251 saved on the guest's computer is moved to the host the first time that guest joins after updating.
* The guest's throwaway copy of the host's world is never saved, so the guest's Continue button still opens their own game.
* Multiplayer has its own screen in the main and pause menus, built from the game's own UI and usable with a controller. Joined games are remembered under **Recent games**.
* There's no port to type. The host uses UDP 16500, or the next free port up to 16509, and asks the router to open it through UPnP. Guests join with an IP address alone.

This is version **0.2.0**. Players can connect only when they have the same release, so players on SRMP 1525 or an older calm-coop release can't join by mistake.
