# Combat in Dungeon Mastr

Combat in *Dungeon Mastr* is a crucial part of gameplay, allowing players to test their skills against each other, non-player characters (NPCs), or AI-driven enemies. The combat system draws inspiration from classic **Advanced Dungeons & Dragons (AD&D)** mechanics, with an added layer of determinism powered by the **Bitcoin Testnet4 blockchain**.

## 1. Types of Combat

### **Player vs. Player (PvP) Combat**
Players can engage in **PvP combat**, but it requires mutual consent. Both players must **agree to fight**, and this agreement is recorded on the blockchain as a transaction. The fight’s outcome is then determined based on a blockchain hash, ensuring a fair, transparent, and verifiable process.

#### Steps for PvP Combat:
1. **Agreement**: Both players agree to a duel or battle and signal this through an **on-chain transaction**.
2. **Combat Resolution**: The **transaction hash** serves as the source of **entropy** (randomness) to resolve the fight, using mechanics like AD&D’s attack rolls, damage, and hit points.
3. **Result Recording**: Once the combat is resolved, the **winner and loser** are recorded on the blockchain, and any experience points (XP) or coins transferred between players are logged.
   
   Example:
   - Player A and Player B agree to fight.
   - The transaction that formalizes their combat is used as a seed to simulate dice rolls (d20) for attacks, defense, and damage.
   - Player A wins the fight, and their victory is stored on the blockchain.

### **Player vs. NPC Combat**
Players can also fight **NPCs**, which are controlled by the **Dungeon Mastr**. NPCs range from simple creatures to powerful monsters, each with their own stats and combat abilities.

#### Steps for Player vs. NPC Combat:
1. **Encounter**: Players may encounter NPCs while exploring dungeons or interacting with the world.
2. **Combat Mechanics**: Combat against NPCs follows the same basic structure as PvP combat, with attack rolls, damage, and outcomes determined by blockchain entropy.
3. **Dungeon Mastr Control**: The **Dungeon Mastr** controls the NPC’s actions, ensuring that they follow logical tactics and provide a challenge.
4. **Victory**: The result is logged on the blockchain, and players may receive coins, XP, or items as rewards for defeating NPCs.

### **Player vs. AI Combat**
*Dungeon Mastr* features **AI-driven combat**, where intelligent systems simulate the actions of NPCs or even certain environments. These AI hybrids can automatically control the behavior of enemies, allowing for dynamic and challenging encounters.

#### Steps for Player vs. AI Combat:
1. **AI Engagement**: Players engage with an AI-controlled enemy or system, such as automated dungeon traps or patrolling monsters.
2. **AI Mechanics**: The AI uses a preset logic based on the game’s protocol and follows a strategic approach during combat.
3. **Blockchain Resolution**: Similar to PvP and NPC combat, the AI battle’s outcome is determined by a blockchain transaction’s entropy, ensuring fairness.
4. **Outcome Logging**: The result is recorded, and any XP or rewards are automatically assigned to the player.

## 2. Combat Mechanics

The combat system in *Dungeon Mastr* is inspired by **AD&D** mechanics. Here are the core mechanics:

### **Attack Rolls**
- Each player, NPC, or AI-controlled enemy makes an **attack roll** to determine if their attack lands.
- The attack roll is simulated using a **d20 system** based on the **transaction hash** from a recent Bitcoin Testnet4 transaction.
- Players or NPCs may have **modifiers** based on their stats (such as Strength for melee or Dexterity for ranged attacks).

### **Damage Rolls**
- If an attack hits, a **damage roll** is made using the entropy from the blockchain transaction.
- The type of damage dice (e.g., d6, d8, etc.) depends on the character's weapon or abilities.
  
   Example:
   - Player A attacks an NPC, rolls a 15 on the d20 (using the transaction hash), and hits.
   - The blockchain entropy determines a damage roll of **6** using a d8.
   - The NPC takes **6 points of damage**.

### **Hit Points (HP) and Death**
- Each character, NPC, or AI enemy has a pool of **hit points (HP)**. When an entity’s HP drops to zero, they are **defeated** or **killed**.
- Defeated players in PvP may lose coins or other rewards to the victor, while NPC or AI enemies might drop coins or items.

### **Experience Points (XP)**
- Players earn **XP** for successfully defeating opponents (whether other players, NPCs, or AI). This XP contributes to character progression and leveling up.
- Combat victories are logged on the blockchain, ensuring that XP gains are transparent and immutable.

## 3. Blockchain as a Source of Entropy

All combat outcomes are determined by entropy derived from **Bitcoin Testnet4 transactions**. This provides:
- **Fairness**: Every fight’s result is cryptographically verifiable, and no one can tamper with the randomness of the outcomes.
- **Transparency**: Since every battle is logged on the blockchain, players can always verify the fairness of the combat results.
- **Randomness**: The transaction hash serves as a source of randomness, simulating dice rolls for attack hits, damage, and other combat-related mechanics.

### Example:
- Player A and Player B agree to a fight.
- They initiate a transaction on Bitcoin Testnet4 to formalize the fight.
- The transaction hash is parsed to simulate the **attack rolls** (d20) and **damage rolls** for both players.
- Player A rolls higher, hits Player B, and deals 5 points of damage, winning the battle.
- The result is permanently stored on the blockchain.

## 4. Combat Rewards

Victorious players in combat (whether PvP, NPC, or AI encounters) may receive various rewards, including:
- **Coins**: Copper, Silver, or Gold Coins can be won in combat. PvP combat may allow players to wager or take coins from defeated opponents.
- **Experience Points (XP)**: Players gain XP from successful battles, contributing to their overall progression.
- **Items and Loot**: NPCs or AI enemies may drop special items or gear as rewards for players.

## 5. Inactivity and Combat

In *Dungeon Mastr*, **combat inactivity** also has consequences. If a player does not engage in any combat or gameplay activity for **2016 blocks** (~two weeks), their character may face consequences, such as **death** or loss of rewards.

## Conclusion

Combat in *Dungeon Mastr* is a dynamic and engaging system that leverages the fairness and transparency of the **Bitcoin Testnet4 blockchain**. Whether battling other players, facing off against NPCs, or challenging AI-driven enemies, the combat system ensures that outcomes are verifiable, fair, and exciting. The integration of blockchain entropy provides a fresh twist on classic AD&D mechanics, creating an immersive and competitive experience.

For more details on how characters interact with the game, [visit the characters page](characters).

[[combat_mechanics]]

[[hitpoints]]