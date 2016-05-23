Secret Project: Hyper-Reactive armor - stores a value per hex, and if it would be destroyed and still has charges left, ignores ALL damage and subtracts a charge.  Charges are restored... when? Could just recharge slowly in a tick function, or perhaps when the armor is repaired to max hp.  Acts as a flat upgrade to reactive armor because unlike reactive, HP is never wasted, charges are also never wasted (if the HP can absorb the hit, it does so - otherwise the charge saves the armor tile) there's no maximum it can block, all that sort of stuff.

Analysis: Seems doable, but balancing may be a bit weird.

---

Secret Project: Spatial rift armor - when incoming damage hits it going a particular direction, it absorbs the entire damage event and cancels it, but also causes new secondary damage events (doing the same type of damage) at alternative directions.  Makes sure never to assign damage to another spatial rift hex, so a ring of this armor around, say, an AM generator will -ensure- that nothing will ever damage that AM generator while the armor holds.  Has a certain number of activations, shared between the entire linked armor set (unlike most armor spatial rift systems ARE contiguous, and so you could have multiple different ones).  When it runs out of activations, does absolutely nothing and damage goes through unimpeded.

For extra credit and a massive coding headache (possibly even impossible) make this a modifier like Bulkhead, so you just ring your AM core in spatial rift modifiers (possibly spilling over onto other systems).

Analysis: Would have been doable if not for Particle Lances and Warheads.

  Honestly that's good though, don't want something to be uncounterable
  -- Darloth

---

Intergalactic artillery cannon:
Would take heavy scripting, but a planetary cannon that spawns an uncontrollable ship that's basically just a self-destruct device and a rocket motor and maybe a layer of basic armor, and hurls it at the target.  Said target can and probably should be in a different star system, but since it's an actual ship being used as a projectile, it can be intercepted by anything along the way.

Analysis: Exceeds coder skill level.