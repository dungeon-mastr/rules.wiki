# Monsters in Dungeon Mastr

Monsters are a fundamental part of the *Dungeon Mastr* world, providing challenges and rewards for players. Each monster has unique stats, abilities, and behaviors, often inspired by classic **Advanced Dungeons & Dragons (AD&D)** mechanics but with a blockchain twist. When players encounter monsters, combat is resolved using the same **entropy-based system** that governs player combat, ensuring fairness and transparency.

This page introduces two easy-to-start monsters: the **Goblin** and the **Giant Rat**. These creatures are designed for early-game encounters and can be fought in both dungeon settings and wilderness areas.

## 1. Goblin

### Overview:
Goblins are small, sneaky, and often found in groups. They are known for their cunning and tendency to ambush adventurers. While not particularly strong, they can overwhelm players with numbers and agility.

### Goblin Stats:
| Attribute      | Value                       |
|----------------|-----------------------------|
| **Hit Points** | 7 HP                        |
| **Armor Class**| 15 (leather armor, shield)  |
| **Attack**     | +2 to hit, 1d6 damage (short sword) |
| **Speed**      | 30 feet                     |
| **Alignment**  | Chaotic Evil                |
| **XP Reward**  | 25 XP                       |

### Combat Tactics:
- **Ambush Attack**: Goblins prefer to strike from the shadows, taking advantage of surprise attacks whenever possible.
- **Mob Tactics**: If there are multiple goblins, they often fight in a coordinated manner, attacking in numbers to overwhelm stronger foes.
  
#### Combat Example:
- A goblin attacks a player, using the **transaction hash** to generate the attack roll.
  - Attack Roll: If the hash generates a result of 15 or higher, the attack hits.
  - Damage Roll: Using a 1d6 roll derived from the next byte of the transaction hash, the goblin deals between 1 and 6 points of damage to the player.
  
  The combat outcome, whether the goblin hits or misses, is recorded on the blockchain.

### Loot and Rewards:
- Players who defeat a goblin might find **1d4 Copper Coins** or minor items such as daggers or crude armor.

---

## 2. Giant Rat

### Overview:
Giant Rats are often found in dark, dank environments like sewers or abandoned dungeons. While weak individually, they can be dangerous in swarms. These creatures have a bite attack and sometimes carry diseases, adding a level of risk to their encounters.

### Giant Rat Stats:
| Attribute      | Value                       |
|----------------|-----------------------------|
| **Hit Points** | 5 HP                        |
| **Armor Class**| 12 (natural armor)          |
| **Attack**     | +1 to hit, 1d4 damage (bite) |
| **Speed**      | 30 feet                     |
| **Alignment**  | Neutral                     |
| **XP Reward**  | 10 XP                       |

### Combat Tactics:
- **Swarm Behavior**: Giant Rats often attack in groups, trying to overwhelm adventurers through sheer numbers.
- **Disease Bite**: On a critical hit, a Giant Rat may infect its target with a disease, leading to future penalties if untreated.

#### Combat Example:
- A Giant Rat bites a player. The transaction hash determines whether the attack hits and the damage dealt.
  - Attack Roll: The first 2 bytes of the transaction hash determine the attack roll, and the Giant Rat needs to roll a 12 or higher to hit.
  - Damage Roll: The next byte determines the damage, using a 1d4 roll. If the byte `07` is selected, it converts to 7 % 4 + 1 = 4, dealing maximum bite damage.

### Loot and Rewards:
- Giant Rats typically don’t carry treasure, but players may receive **5 XP** per rat they defeat, with the potential for small amounts of copper or dungeon loot depending on the location.

---

## Encountering Monsters

Monsters in *Dungeon Mastr* are often encountered during dungeon explorations or wilderness travels. Players may come across them randomly, or they may be deliberately placed in key locations by the **Dungeon Mastr** to add challenge and excitement to the adventure. All monster encounters are logged on the blockchain, creating a permanent record of the battle and its outcome.

### Combat Flow with Monsters:
1. **Encounter Initiation**: The **Dungeon Mastr** sets up the encounter, or a random event triggers the combat.
2. **Attack and Damage Rolls**: The **transaction hash** or **SHA-256** of a previous transaction generates the necessary entropy for attack rolls, damage calculations, and any special abilities the monster may have.
3. **Outcome Logging**: Once the combat is resolved, the monster's defeat or victory, along with any XP or loot gained by the player, is recorded immutably on the blockchain.

---

## Future Monsters

As *Dungeon Mastr* evolves, more monsters will be added to the game. Each new monster will come with its own stats, abilities, and behaviors, all designed to challenge players and create dynamic, fun encounters.

---

For more information on combat mechanics, [visit the combat mechanics page](combat-mechanics).
