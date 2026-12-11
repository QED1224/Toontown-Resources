<a id="cfo"></a>

# C.F.O.

<a id="cfo-1"></a>

## How is the C.F.O. reward chosen?

Both the overall type (e.g., Toon-up) and the subtype (e.g., +80) of the Unite are selected at random.

In Toontown Rewritten, Toon-up Unites come in +20, +35, +50, +65, and +80. A toon can hold 100 of each Unite, and using a Toon-up or Gag-up Unite starts a cooldown: three minutes outside of battle, or three rounds in one.

<a id="cfo-2"></a>

## How does the C.F.O. choose which toon to attack?

At the start of the Crane Round, a list named `toonsToAttack` is created which contained the ID of every toon in the C.F.O. battle sorted randomly. Toons are then attacked according to this order: the toon at position 0 is attacked first and then its ID is appended to the end of the list. This cycle repeats for the duration of the battle. As the battle progresses, the C.F.O. will take less time to cycle thru `toonsToAttack`, eventually taking 7.84 seconds between each attack cycle. The attack cycle timer restarts at the beginning of each directed attack, when the C.F.O. begins turning towards the next targeted toon.
