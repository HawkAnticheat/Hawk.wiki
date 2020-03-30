Written by Islandscout, January 4, 2020

For developers who wish to update Hawk or make it compatible with other Minecraft versions, unfortunately there is no easy way to accomplish this. Hawk's framework is strictly designed and optimized for Minecraft 1.7 and 1.8. Attempting to run Hawk on another server version will result in errors, and attempting to check players who don't run Minecraft 1.7 or 1.8 may falsely trigger the anticheat.

# What has changed
NMS (code in net.minecraft.server) has changed. Because Hawk depends on Minecraft's internal server code, you will deal with a handful of compilation errors if you try compiling it against a different server version.

As far as I know, since 1.9, "player packets" (a.k.a. C03PacketPlayer or PacketPlayInFlying packets) have been renamed and are no longer sent every client tick. This packet is essential for keeping track of client ticking times and is used as a time reference to check for autoclicker and fastbreak cheats. Players on 1.9+ will falsely flag for these checks. Additionally, it is used by the TickRate check (a timer check) to ensure that players are not speeding up their game clock in attempt to move faster, use items faster, etc.

I believe that since 1.9, the order of some events in the tick stack has been swapped. For instance, now when attacking an entity, the swing animation packet is sent after the entity interaction packet. This obviously flags packet-order checks in Hawk.

I've heard that some motion logic (the slight nuances, such as holding off position packets until the player has moved at least 0.03 blocks) has changed in the newer versions. As Hawk's movement checks become more strict, there is a greater risk that 1.9+ players will trigger the anticheat simply by moving.

Have fun with client-sided vehicle movement, elytras, sneaking, swimming, and combat mechanics.

# What needs to be known about Hawk in the case of updating
At this point, the entire anticheat should be rewritten from scratch. However, persistent individuals might find the following information helpful:
* Player information is stored and ticked in the player profile class `me.islandscout.hawk.HawkPlayer`.
* The actual packet interception code is located in the implemented classes in `me.islandscout.hawk.module.listener`. The number at the end corresponds to the major version of Minecraft.
* Packet processing and dispatching to checks is done in `me.islandscout.hawk.module.PacketHandler` in the processIn(Object, Player) method. Packets are converted to Hawk events `me.islandscout.hawk.event.Event`. Their preProcess() is called, then they are dispatched to checks, and then their postProcess() is called. Finally, the method returns whether the event wasn't cancelled. The boolean that it returns is used to handle packet dropping.
* Checks are all the implemented classes in the child packages in `me.islandscout.hawk.check` and they are instantiated by `me.islandscout.hawk.module.CheckManager`. NOTE: Unlike some anticheats which have multiple instances of every check for each player (a.k.a. "per-player checks"), Hawk has only one instance of every check.
