A beaten boss pays three ways: vanilla experience, a piece of loot for each player who fought hard enough, and a few potion effects. This page explains who gets what.

## Who gets a share

When the boss dies, each player’s share of its health decides their part. Their pets’ damage counts as theirs, and so does damage nobody dealt by hand, like a fall after a knockback, lava, or poison: it goes to the players who hit the boss in the last 30 seconds, split by what each dealt. A player who fights alone gets the whole boss.

| You get | When you dealt at least |
|---|---|
| Vanilla and Mo’Bosses experience | any damage, split by share |
| A kill toward your level | 15% of its health (`progression.min_share`) |
| Loot | about 28% (`loot.min_damage_share`) |
| Rewards | about 28% (`min_damage_share` in `rewards.yml`) |

In a group the thresholds come down, to 60% over the number of players at most (`progression.group_share`). So four friends who split a boss evenly all get their loot. After a kill, each player reads in the chat what they got and why it was less or more (`broadcast.kill_notes`).

## Vanilla experience

A boss drops its mob’s experience, times the class’s multiplier, times a curve by level (`formula.experience`). A level 1 Common zombie gives 8, a bit more than a zombie’s 5. From level 30 a Common gives more than the Ender Dragon’s 500, and a level 100 Mythic gives 20,000.

## Loot

`loottable.yml` holds over 600 entries, 203 of them with their own names and lore.

1. Each player who dealt enough gets items of their own, which only they can pick up: one, two from level 20, and three from level 40 (`loot.items`).
2. For each item, the boss picks a class first: its own, or one below at ×0.6, ×0.3, ×0.15, ×0.08, ×0.03 of its own odds. A Legendary boss drops Legendary loot about half the time, however many entries the lower classes have.
3. Within that class, the item comes by weight from the entries whose level range holds the boss’s level.
4. The amount grows a little with each level above the entry’s lowest (`loot_settings.per_level_drop_factor`, or the entry’s own `per_level`).
5. Tools and armor may come partly worn, between 10% and 90% durability. Better classes lean toward the top (`loot.random_durability`).
6. Each boss type adds its own entries to the table: emeralds and books from an evoker, arrows and crossbows from a pillager, breeze rods from a breeze (`types`).

No boss drops blocks you dig or craft by the stack, like cobblestone, dirt, gravel, sand, logs, or planks. Blocks in the table are worth something: iron, gold, copper, lapis, emerald, diamond, and coal blocks, anvils, hoppers, and the like.

Rare, epic, legendary, and mythic items are announced to everyone (`broadcast.rare_loot`). Each player reads an item’s name and lore in their own language.

Two things tip loot toward rare items:

- **Pity.** After 8 to 12 drops in a row with nothing rare, the next one is rare at least (`loot.pity`). Common and Uncommon bosses don’t count toward it, and pity never gives more than the boss’s class.
- **The survival bonus.** The longer you live, the heavier rare and better items weigh (`loot.survival_luck`).

### Bonus loot

Mobs found only in raids, mansions, bastions, fortresses, trial chambers, and monuments may drop one more item per kill, from their type’s own entries (`bonus_loot_chance` in `bosses.yml`): an evoker or a ravager half the time, a piglin brute or a breeze about a third, a vindicator or a guardian a quarter. It’s one item per fight however many fought, for one of the players who got loot, picked by their shares, so a group doesn’t multiply it. It never moves the pity count.

### The game’s own drops

A boss also drops what its mob always does, Looting’s extra included, and more of it: times 1 + level × 0.03 × its class’s share, 1 for Common up to 2 for Mythic (`loot.vanilla_drops`). A level 10 Common gives ×1.3, a level 50 Epic ×3.25. A fraction adds one more by its own chance, so ×1.3 of one ender pearl gives two 30% of the time. These drops lie on the ground for everyone, as always. The boss’s gear and what it carried, items that don’t stack, nether stars, the dragon egg, and heads drop as they are.

Spawner bosses farmed in one spot give less experience and loot after the third, and it comes back with time (`spawner_fatigue`). Natural bosses never do.

### An entry in `loottable.yml`

```yaml
- { material: MACE, mobclass: legendary, min_level: 60, max_level: 100, amount: "1", weight: 0.06, random_durability: true, enchantments: { density: "1-3" }, itemClass: legendary, id: judges_hammer }
```

| Key | What it does |
|---|---|
| `material` | An item id, like `DIAMOND_SWORD` or `minecraft:diamond_sword` |
| `mobclass` | The lowest boss class that drops it |
| `min_level`, `max_level` | The boss levels it drops at |
| `amount` | A number or a range like `"2-6"` |
| `weight` | Its odds against the other entries |
| `random_durability` | Comes partly worn |
| `enchantments` | `id: level` or a range, like `{ sharpness: "1-2" }` |
| `per_level` | Its own growth per level instead of `per_level_drop_factor`: a type’s supplies grow by 0.04, its single valuable items by 0 |
| `types` | Boss types, like `[ EVOKER ]`, that drop it on top of the shared table |
| `itemClass` | `rare`, `epic`, `legendary`, or `mythic`: announced to everyone |
| `id` | Its name and lore come from `items.<id>` in `lang/`, in each player’s language |
| `title`, `lore` | A fixed name and lore for everyone instead, in MiniMessage or with `&` codes, as in 1.x |

## Rewards

After a kill, each player who dealt enough gets a few potion effects from the pool of the boss’s class, plus absorption hearts for Rare bosses and up. Durations and strength grow with the boss’s level.

| Class | Effects | Extra hearts |
|---|---|---|
| Common | 1 | 0 |
| Uncommon | 1–2 | 0 |
| Rare | 2 | 2 |
| Epic | 2–3 | 4 |
| Legendary | 3 | 6 |
| Mythic | 3–4 | 8 |

Rewards first put out a burning player and clear poison, wither, slowness, and the like. Then the player waits for the next rewards: twice the effects’ duration, between 8 seconds and 3 minutes. The wait lives on the player, so a relog doesn’t reset it. `rewards.yml` holds all of this.

Next: [Player levels](Player-levels)
