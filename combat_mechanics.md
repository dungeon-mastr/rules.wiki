```md
# Combat Mechanics in Dungeon Mastr

In *Dungeon Mastr*, combat is driven by **blockchain-based entropy**, ensuring that every battle outcome is fair, transparent, and verifiable. The combat mechanics are inspired by **Advanced Dungeons & Dragons (AD&D)** but are enhanced by using the **Bitcoin Testnet4 blockchain** to provide randomness and determinism. This page explains how combat works, how transaction hashes are used to generate entropy, and how additional entropy is derived from **SHA-256** hashing if needed.

## 1. Combat Overview

Combat in *Dungeon Mastr* can occur between players (PvP), players and NPCs, or players and AI-driven enemies. Every action in combat — from attack rolls to damage dealt — is influenced by **random entropy** generated from a **Bitcoin Testnet4 transaction hash**. This ensures fairness and prevents tampering with the results.

### Combat Actions:
- **Attack Rolls**: Determines if an attack hits or misses based on a d20 roll.
- **Damage Rolls**: Determines how much damage is dealt once an attack lands.
- **Special Abilities or Spells**: If a character has special abilities or spells, additional dice rolls may be used to calculate effects, all based on blockchain entropy.

## 2. Using the Transaction Hash for Entropy

The **transaction hash** from a **Bitcoin Testnet4 transaction** serves as the core source of randomness for combat actions. Here's how it's used in combat:

### Example Transaction Hash:
```plaintext
00000000000000000007c5ebf7a2c6c64e6c2b08377608f84221560c527ccdd5
```

### Step-by-Step Process:
1. **Attack Roll**: The first 2 bytes (or characters) of the transaction hash are converted to decimal to simulate a d20 roll.
   - In the example above, the first 2 bytes are `00`. Converting `00` to decimal gives `0`, which represents a roll of **1** (since `0` rolls are mapped to 1-20).
   - The attack roll result (between 1 and 20) is used to determine whether the attack hits or misses, based on the opponent's armor class (AC).

2. **Damage Roll**: If the attack hits, the next byte in the hash is used for the damage roll.
   - The third byte in the hash (`07` in this case) is converted to decimal (`7`), which can be used to roll for damage.
   - Depending on the weapon or ability, this number might be modified (e.g., modulo operation to scale the result to a d6 or d8).

3. **Additional Dice Rolls**: If further entropy is needed (e.g., for multi-roll attacks, spells, or critical hits), subsequent bytes from the transaction hash are used to simulate additional dice rolls.

#### Example:
- **Attack Roll**: The first 2 bytes `00` convert to a **roll of 1** (a miss in most cases).
- **Damage Roll**: If the attack had succeeded, the next byte (`07`) would give **7** as the damage roll, which could be scaled to fit the weapon’s dice (e.g., `7 % 6 + 1` for a d6 roll, giving a result of **2**).

## 3. Need for Additional Entropy: Using SHA-256 of the Transaction Hash

In some cases, a single transaction hash may not provide enough randomness (e.g., in extended combat or for special abilities requiring multiple rolls). When this happens, we use the **SHA-256** hash of the original transaction hash to generate more entropy.

### How to Use SHA-256 for Extra Entropy:
1. **Generate the SHA-256 Hash**: When more entropy is required, the system generates a **SHA-256 hash** of the original transaction hash.

   Example:
   ```plaintext
   SHA-256("00000000000000000007c5ebf7a2c6c64e6c2b08377608f84221560c527ccdd5") 
   = b3a7cb6d3c581ef53d9e1bf2efcf0bb632f83a50fd79cb94b0d2f47e5b5df722
   ```

2. **Extract New Bytes for Rolls**: The SHA-256 hash provides 64 new hexadecimal characters (32 bytes). These new bytes can be used in the same way as the original transaction hash for additional rolls, ensuring there is always enough entropy for the combat sequence.

### Example Use Case:
- After using the first 6 bytes of the original transaction hash, the system moves to the **SHA-256 hash** for more rolls.
- The new hash, `b3a7cb6d3c581ef53d9e1bf2efcf0bb632f83a50fd79cb94b0d2f47e5b5df722`, provides the next series of random numbers needed for combat resolution (e.g., `b3` can be converted to decimal for another roll).

This method guarantees that even long and complex combat encounters have a **consistent source of verifiable randomness**.

## 4. Combat Flow Example

Let’s walk through a sample combat scenario between two players.

### Combat Setup:
- **Player A** and **Player B** agree to fight.
- The transaction that formalizes their combat is used as the source of entropy.

#### Step 1: Attack Roll
- **Player A's Attack**: The first 2 bytes of the transaction hash (`00`) are used for the attack roll. This converts to a **roll of 1**, which is a miss.
  
- **Player B's Attack**: The next 2 bytes of the hash (`07`) convert to a roll of **7**. If Player B needs a roll of 10 or higher to hit Player A, this attack also misses.

#### Step 2: Damage Roll
- If one of the attacks had hit, the next byte in the hash would be used to roll for damage. For example, `c5` could be used to generate a roll of **197**, which would then be scaled to the weapon’s damage dice (e.g., `197 % 8 + 1` for a d8 roll).

#### Step 3: Special Abilities or Spells
- If either player has a special ability (e.g., a critical hit or spell), additional bytes from the transaction hash or the **SHA-256 hash** can be used to provide the necessary randomness.

## 5. Verifiable Combat Results

Because all combat is driven by transaction hashes and SHA-256 hashes, the results are:
- **Fair**: No one can manipulate the results, as the hashes are derived from public blockchain data.
- **Verifiable**: Anyone can verify the combat rolls by looking at the transaction hash and reproducing the same rolls.
- **Immutable**: Once recorded, the results of the combat are stored on the blockchain, ensuring a permanent record.

## 6. Special Combat Situations

### Critical Hits and Fumbles
- If the attack roll is a natural **20** (derived from the transaction hash), it may be treated as a **critical hit**, which could trigger additional damage rolls.
- A roll of **1** might be considered a **fumble**, potentially penalizing the attacker.

### Multi-Attack Abilities
- For characters or enemies with multi-attack abilities, multiple bytes from the transaction or SHA-256 hash are used to simulate each attack.

## Conclusion

Combat in *Dungeon Mastr* combines classic tabletop mechanics with cutting-edge blockchain technology. By using **transaction hashes** and, when needed, **SHA-256 hashing**, we ensure that every fight is fair, verifiable, and completely transparent. This approach adds a layer of trust and provable randomness to the game, making every encounter an exciting and unpredictable event.

For more details on how characters interact with combat, [visit the characters page](characters).
```