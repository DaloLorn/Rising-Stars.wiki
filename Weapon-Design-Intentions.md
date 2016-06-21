# Overall

Flagship weapons should be good at taking out smaller targets, adequate at same or bigger targets - because flagships will shoot everything and are typically (but not always) larger than support craft.

Support weapons should be specialized somewhat towards taking out larger targets - because support craft are usually small, and they should still be effective small.  They can be built larger but risk overkill, but then you can always just put multiple smaller copies of weapons on it.

HexSize for HexSize, a support weapon should always be less overall effective than a flagship weapon - because flagship weapons require power, and go on ships with a maint cost.  Support weapons should be simple, reliable, and cheap feeling.

Typically Support weapons will aim to be only 80% as effective as a similar Flagship weapon, for the same size, hexes, cost, etc.  This represents integrated power supplies, reinforced construction, etc.  The individual hexes might be slightly tougher and more massive as a result of this. (do this via a global modifier that can be adjusted across the board) 

# Basic Tier Weapons

## Lasers

Lasers are better than other basic tier weapons because they always hit, and because they are very cheap on supplies.
Lasers are worse than other basic tier weapons because they are really bad at breaking through significant armor.

* Flagship lasers should have a 12 (or 9? Awaiting balance sheet) second beam time, ZERO reload time, and a reasonably low damage-per-second which is also damage per pulse.  Initial balancing should aim to make them do the same DPS per hex-size as they used to, but spread out over longer to make armor more effective against them - this is because laser damage is essentially constant.  Lasers always hit, they hit any size of target just as well, and they don't cost many supplies.  If you fill a ship with lasers or one big laser, you can be assured it will do full damage (before defenses) to anything, therefore its counter should be armor.  Any armor, but especially the specialized ones, since laser damage can be reduced to almost nothing.  Even if it is reduced to nothing, as soon as anything else cracks the armor the constant, always probing nature of flagship beam lasers will keep it useful.
** Lasers beat small fast raiders other things would have trouble hitting.  
** Lasers should cost significant power instead of supplies.
** Laser range should be moderate.

* Support lasers should have a 1.5 second beam time with a 4.5 second reload time, for a total cycle time of 6 seconds.  Their DPS should be about 80% of flagship lasers (do this via a global modifier that can be adjusted across the board) but they should front-load it significantly more.  This is for two reasons.  First, if a flagship has a big impressive beam constantly stabbing out from it, that looks cool.  If EVERY support ship has that, it looks less cool.  Pulsed beams on supports will look nicer.  Second, it's to prevent smaller supports being useless using lasers.   In-lore, since support lasers do not have a major powerplant to draw from they use capacitors, and so they're burst fire.  This is why they're less DPS than the flagship version.  They should at the same size be better at penetrating armor, but less good at actually doing much with it. Ideally they should also have a very slight spread, so they can miss small targets with their initial pulse.

## Missiles

Missiles are better than other basic tier weapons because their DPS is higher and they never miss.
Missiles are worse than other basic tier weapons because they cost more supplies, and their long range version is on a long cycle time.

Missiles come in two versions, long range or short range.  These versions should do equal damage per warhead, but the long range versions should cost significantly more supply, and fire slightly slower thus doing less DPS.  For visual niceness and also alpha effectiveness, I think long range missiles should fire in ripple salvos of 3 or so, and close range rockets should fire at a constant rate (the opposite of what currently happens).

Their DPS should be higher than any of the other basic weaponry (perhaps 100% of a fully accurate mass driver for long range, 120% of that for rockets?), but their supply costs should be at least double that of a mass driver.  They require very low (none?) power requirements and their launchers are not heavy, making them excellent for hit and run ships, especially those with shields rather than armor.

    * Missiles should penetrate armor by doing enough damage to blow right through it, leaving a good hole for other hits to exploit.

* Support missiles should only be the long range type, and they should be pretty similar except they are just less good.  Can you think of any differentiator here?  Missiles are pretty much missiles.  I'd make support missiles do the exact same warhead damage per hexsize, but fire less often to get to their balance point (less efficient but more reliable autoloaders or something).  This naturally makes them good against bigger things too.

* Supports should however get Dumb-Fire rockets, which are even shorter range, do equal DPS, but significantly reduced (still high) supplies.  These are ideal as a close in weapon or a raiding weapon, but their supply cost should limit them basically to bombing runs if as raiders.  These should fire in massive volleys with almost no gap between shots, ideally have a fancy trail, but would have zero tracking.  Then they should require a significant reload penalty.  This also makes them not such a hard counter to any armor, even though they should still be pretty effective due to the long reload time.  High alpha-per-rocket, high shot count, long reload.  You'd want to use these on raiding supports to kill singular large ships, where the spread of the dumb-fire rockets won't matter and their full alpha damage can apply to a single target.

## Mass Drivers

Mass Drivers are better than other basic tier weapons because they have low requirements to deal large DPS, and penetrate armor quite well.
Mass Drivers are worse than other basic tier weapons because they have travel time and they miss.

Best DPS against large targets or close range
Come with no-tech-required modifiers (or just a separate weapon system?) to choose between long range, high accuracy, long cooldown, or short range, low accuracy, low cooldown.

Potential: Could make mass drivers on flagships be mode-switchable, add an ability to the fleet to toggle on or off a given status.  When the status is on, mass drivers are slow firing but accurate, when the status is off, inaccurate but rapid fire.  Difficult, microy (could we automate this? Perhaps the ability is autofire, fairly short range, so it triggers itself if anything gets into really short range, then expires... that could work), but would make mass drivers very cool and give them a nice differentiator they currently don't have.  They'd still suck vs moving targets, but being able to use a brawling fleet to suddenly be a railgun sniper fleet has LOTS of potential in my opinion.
Edit: I believe this is doable with some fancy footwork on the Effector's OnTrigger.  At that point we have both the originating object, the effector itself, and also the target.  We can check the range as well as the nominal range of the gun in question, and add/remove a status from the ship at this point, and the status has an AddModifier hook that changes the spread and reload rate of railguns on that ship.  Since the OnTrigger happens before the actual gun fires, this status change -should- work even if you have lots of railguns of different sizes, although that could also cause significant lag depending on how much weight adding/removing a status several times a gameloop is.  Alternatively it might only apply to the next shot, and will apply to all guns so I'm unsure.  Alternatively, we could make this a new weapon system and limit it to one per ship, but I don't like that idea - let's test the autostatus first.

Mass drivers cost supplies, but not as much as missiles.  Mass drivers require power, but not as much as lasers.  Mass drivers are slightly heavier than missiles, but also more resistant to damage than the other two weapon types.  They are intended for big tough ships with armor that get close to things and blast them.

Their on-paper DPS should be very high, but their effective DPS will be much lower against any smaller targets.  

** Mass driver armor penetration should be strong enough to ignore at least one of any first tier armor hex.

** Mass Drivers should lose vs raiders, of any sort.

## Torpedoes

Torpedoes are better than other first tier weapon systems because they are very long range, do area damage, and do not cost many supplies
Torpedoes are worse than other first tier weapon systems because they do only adequate DPS, are terrible vs single targets, and are heavy and energy-reliant.

Torpedoes should not cost a lot of supplies, because that doesn't give them a useful niche and because they just don't work well like that.  Instead, they should cost some supplies, but a LOT of energy - even more than lasers.  In lore, this should be described as building up a big plasma projectile around the guided torpedo core and then firing it.

* Flagship torpedoes should have a nice significant AoE that scales up well, humongous range, massive power requirements and be very massive themselves.  This is to ensure that they're not so good on hit and run vessels (power requirement means shields are mostly out, extra mass means you can't fit much armor to it and still have it go very fast) but are excellent in the sustained long range bombardment option.

** Torpedoes should kill anything that can't get up close to them, but especially fleets of smaller ships.  Torpedoes should be okay against raiders if the raiders are slow enough for the torpedo projectile to actually catch up with them.

* Supports should not get typical torpedoes, but they should get Plasma Bombs - These fire in a salvo of 5 or so, have massive spread with large AoE, and moderate range, then a really long reload.  They shouldn't cost a huge amount of supplies either, less than dumbfire rockets or indeed any sort of rockets... maybe about as many as mass drivers, but they should have a much longer cycle time.  These are the weapons you want your raiders to have when you want a bombing strike against large numbers of smaller craft.  The visual effect of this should be half a dozen big projectiles scattering all over your fleet not aimed at anything in particular, and then breaking into space-filling clouds of explosions.

# Advanced Weapons

## Hyper Dense Lasers

These should add significant armor piercing to lasers without losing their 100% accuracy.  On flagships they should do maybe 90% of the DPS of basic lasers, but be on a ripple-style attack pattern, maybe 0.5 pulse, 4 shots per salvo, then a 3 second reload.  Each of those 0.5 pulses should do double or triple the laser damage of basic lasers, enough to punch through any armor that isn't anti-energy specific.

* Unlocking Hyper-Dense lasers should also grant a passive boost to support lasers, either giving them a second 1.5 second pulse or reducing the downtime or something like that.

## Plasma Cannons

Not sure how to tweak the base weapon system, but unlocking the node should also give a passive buff to all torpedoes, making them ALSO do lasting plasma damage-over-time to all their targets.

## Muon Cannons

These should be more accurate than normal mass drivers and penetrate armor much MUCH better - amp up that side of them as it's hard to see in the vanilla game. Make them skip the first two or three tiles of any basic armor, and skip at LEAST one of any specialized armors.  The counters to muon cannons should ideally be lots of shields.

Could passively increase Support mass driver's penetration and accuracy a little bit, just generally improve them slightly.  Don't think supports should get Muons specifically.

## Shock Missiles

I've never worked out why these were added.  I've never ever had a problem cracking shields, so a missile that mostly only does that just doesn't seem worthwhile... however, for what it's worth, maybe this should just be a modifier node that upgrades all your missiles to do more shield damage or something?  I don't know here.

## Other Stuff

No ideas yet.