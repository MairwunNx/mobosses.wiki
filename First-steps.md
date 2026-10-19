You installed Mo’Bosses ([Installation](Installation)). Now meet a boss, see what you gained, and tune how often bosses come.

## 1. Spawn a boss

Bosses come by themselves, but you don’t have to wait. As an operator, run:

```
/mobosses spawn zombie 30 epic
[Mo’Bosses] Spawned [Lv. 30] [Epic] Rotface
```

The boss appears two blocks ahead of you. From the console, add coordinates and a world: `/mobosses spawn zombie 30 epic 100 64 -200 world`.

## 2. Beat it

Hit the boss, and its health bar shows up for you. Every hit may set off one of its [abilities](Abilities); the warning shows over your hotbar. When it dies, the chat tells you what you got and, line by line, why it was less or more.

## 3. Check your progress

Run `/mobosses info`:

```
Mo’Bosses · Steve
Level 4/100 · Rank #1
Experience 1240 · Bosses killed 1
Next boss near you any moment
Survival bonus +25% · 1 h 12 min without dying
```

`/mobosses` alone opens the menu with the same card, the best hunters, and your bestiary. [Player levels](Player-levels) explains where the numbers come from.

## 4. Change how often bosses come

Each boss type has its own chance in `plugins/MoBosses/bosses.yml`. To make zombie bosses more common:

```yaml
ZOMBIE:
  spawn_chance: 0.15 # 15% instead of the bundled 9%
```

Run `/mobosses reload`, and new zombies roll with the new chance. No restart needed; bosses already around keep fighting.

## 5. Look at the rest when you need it

- Bosses too strong or too weak? See [Bosses and classes](Bosses-and-classes).
- Players building in claims? See [Claims and protection](Claims-and-protection).
- Want levels on a scoreboard? See [Integrations](Integrations).

Next: [Bosses and classes](Bosses-and-classes)
