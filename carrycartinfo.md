issues

- hightower's elevator is bugged with it
- many PLR maps have map logic that fucks with the mod, ie pipeline
- frontier's flatbed gets deleted

picking up the cart

- in the options menu, at the very top you can select a key to put the cart pickup button. it defaults to `t`
- in console, `cart_carry_lock ` and `cart_place_lock` in seconds to adjust how long you get locked out after picking up or placing the cart. carry lock: after picking up the cart, how long to get locked out of putting it down. place lock: after putting the cart down, how long to lock yourself out of picking it up again. 

cart mechanics
- after picking up a cart, you can only go as far as the next uncapped point. the cart ghost will turn red if you can't place and white when it's happy
- yourself, teammates and enemies can block cart placement. placement on the track requires no player obstruction
- if the carrier dies with the cart, it gets reset to the last checkpoint
- red team can pick up the cart in the normal PL mode and how it works for them is listed in the section below
- you cannot use cart pickup to cap a point. you can only put the cart back down up to 128 units from the next uncapped point
- you cannot drop the cart with the intel drop item key
- when you pick it up, you have 4 mins to put it back down on the track or die from the cart self detonating
- when the cart explodes from time expiry, there is a big explosion but it only hurts the cart carrier. there is no splash damage, etc. also resets to the last checkpoint.
- uber does not protect you from the cart timer-expiry explosion, but you can uber someone with the cart on their back. dead ringer also does not survive. 
- you cannot disguise, cloak, take a teleporter, or use eureka effect teleport while you have the cart. but you can get ubercharged and use jumper weapons
- under the effects of bonk, you cannot pick up or place the cart, but you can pick it up first, then bonk, and wait for bonk to finish to place the cart.
- if you pick up the cart as a spy and get hit with the dead ringer out, cart resets to last checkpoint and you take damage equal to your max hp, before dead ringer resistances. (stock spy will take 125 damage, kunai takes 70, etc)
- when you are carrying the cart, it's "off" - you do not get any HP or ammo regeneration
- when the cart is picked up, placed back on the track or time expires, there are killfeed and center text notifications
- red team (in normal PL) can see a compass (from CTF) that points to where the cart carrier is, and blue team sees the cart carrier with outlines that go through walls
- after a point is capped, there is a lockout period of 30 seconds where neither team can pick up the cart

red team's rules for cart pickup in PL
- if a red player picks up the cart, the timer is 3 seconds
- if a red player dies with the cart, it goes back to where they picked it up
- if a red player brings the cart to spawn, it blows up and they die (just the carrier, nobody else takes damage)
- red carrier is outlined through walls for players of both teams
- if a red player picks up the cart within the last minute of the game, match timer gets paused as long as they hold the cart and match timer resumes when the cart returns to the track
