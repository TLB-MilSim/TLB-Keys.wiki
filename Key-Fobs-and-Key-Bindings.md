# Key Fobs and Key Bindings

Two ways to lock a vehicle without walking into the ACE menu: a key fob that works from a distance, and key bindings that work on the vehicle in front of you.

## Key fobs

<img src="https://raw.githubusercontent.com/TLB-MilSim/TLB-Keys/main/docs/images/program-a-fob.jpg" alt="Manage keys, Cut keys, Program Key Fob (blank)" width="820">

A fob is its own item, blank until you program it.

1. Stand at a vehicle you manage.
2. *Vehicle Keys → Manage keys → Cut keys → Program Key Fob*.

From then on the fob opens that vehicle like a key, and:

- ACE self-interaction → *Vehicle Keys* lists every vehicle it is programmed to
  within range (15 m by default), with *Lock* and *Unlock*.
- The same buttons sit under the fob's own entry in that menu.
- The vehicle **chirps**: twice to lock, once to unlock.
- A key binding does the same without any menu.

One fob can be programmed to several vehicles: program it at each of them.

## Key bindings and key slots

<img src="https://raw.githubusercontent.com/TLB-MilSim/TLB-Keys/main/docs/images/key-bindings.png" alt="Controls, Configure Addons, TLB Keys: lock/unlock nearest vehicle and three key slots" width="820">

Bind these under *Options → Controls → Configure Addons → TLB Keys*. They start
**unbound**, so they never steal a key you already use.

| Binding | What it does |
| --- | --- |
| **Lock/unlock nearest vehicle** | In a seat: the vehicle you are in. Outside: the nearest vehicle any of your keys open, within 5 m of its side — or as far as a fob reaches, if a fob is programmed to it. |
| **Lock/unlock with key slot 1 / 2 / 3** | The same, but only with the key in that slot. |

**Putting a key in a slot:** ACE self-interaction → *Vehicle Keys* → the key →
*Key slot* → the slot. A key sits in one slot at a time, and the key list shows
`[slot 1]` next to it. Slots are remembered for the mission, through respawns
and reconnects.

**Which binding to use:**

- Carrying keys to several vehicles and just want the one in front of you?
  *Lock/unlock nearest vehicle*. It always picks the closest vehicle your keys
  open, so walking up to any of them is enough.
- Want one button for your own car's fob and another for the squad truck? Put
  each key in its own slot.

If a slot's key is not in your pockets, the binding says so instead of opening
the wrong vehicle.

---

Everything else a key can do is in the [Player Guide](Player-Guide).
