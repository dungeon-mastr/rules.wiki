# Character Mechanics in Dungeon Mastr

In *Dungeon Mastr*, the mechanics of character creation, progression, and currency management are intertwined with the **Bitcoin Testnet4 blockchain**. This page outlines how players can create characters, gather coins, track their progress, and how inactivity or death impacts the game. Additionally, we’ll cover how to generate a leaderboard of players based on their wealth.

## 1. Creating a Character

Creating a character in *Dungeon Mastr* is done using a **Bitcoin Testnet4 transaction** with an **OP_RETURN** field. The OP_RETURN serves as a lightweight data storage mechanism, enabling the blockchain to encode the character's creation.

### Steps to Create a Character:
1. **Send a Transaction**: The player initiates a **Bitcoin Testnet4 transaction** with an **OP_RETURN** field that includes specific data related to their **Nostr public key**.
2. **OP_RETURN Encoding**: The OP_RETURN data will encode the player’s Nostr public key and additional metadata, which the **Dungeon Mastr** indexer will use to generate the character.
3. **Character Generation**: Upon receiving the transaction, the Dungeon Mastr automatically creates a character, **deterministically rolling stats** based on:
   - Nostr public key (for deterministic generation)
   - Transaction data (for timestamp and unique randomness)
4. **Character Stats**: Key stats like Strength, Dexterity, Intelligence, and Constitution are rolled based on a predefined system, similar to **AD&D mechanics** (e.g., rolling 3d6 for each stat).

Once the transaction is confirmed, the character is created and ready for gameplay.

## 2. Gathering Coins

Once your character is created, you can start **gathering coins** through various in-game actions, such as:
- **Exploring dungeons**.
- **Defeating monsters**.
- **Completing quests**.
- **Participating in PvP combat**.

Each time you earn or spend coins, your **balance is updated** in the game and displayed on your **character page**.

### Coin Types:
- **1 Copper Coin** = 100 Testnet Satoshis.
- **1 Silver Coin** = 100 Copper Coins (10,000 Testnet Satoshis).
- **1 Gold Coin** = 100 Silver Coins (1,000,000 Testnet Satoshis).
- **Platinum**: Reserved for special rewards.

## 3. Displaying Coins on the Character Page

Each player’s **character page** shows their current balance of in-game currency (Copper, Silver, Gold). The balance is directly tied to the **Testnet Satoshi balance** they’ve accumulated and exchanged.

### Coin Display on the Character Page:
- **Copper**: Displayed as raw copper count (e.g., 250 Copper Coins).
- **Silver**: Displayed as silver count with the leftover copper balance (e.g., 3 Silver Coins, 50 Copper Coins).
- **Gold**: Displayed with the respective silver and copper breakdown (e.g., 1 Gold Coin, 4 Silver Coins, 20 Copper Coins).

This provides an easy-to-read summary of the player’s total wealth.

## 4. Character Stats and Rerolling

When a character is created from the blockchain transaction, **Dungeon Mastr** deterministically generates the character's core stats:
- **Strength**
- **Dexterity**
- **Constitution**
- **Intelligence**
- **Wisdom**
- **Charisma**

### Deterministic Stat Generation:
The system uses the player’s **Nostr public key** and the **Testnet4 transaction data** to generate a random seed. This seed is used to roll stats in a manner similar to AD&D's 3d6 mechanic. The result is a character with **unique but deterministic stats**, meaning the process is verifiable and repeatable for that specific transaction.

### Rerolling on Character Death:
If your character dies in-game, either due to combat or inactivity, you can **reroll** a new character after sending a fresh transaction to the blockchain. This follows the same process of using your Nostr public key and a new transaction to generate stats.

## 5. Character Death and Inactivity

In *Dungeon Mastr*, your character will **die** after **2016 blocks** (~two weeks) of **inactivity**. If your character hasn't made a move, gathered coins, or interacted in any meaningful way for this duration, they are considered dead.

### Death After Inactivity:
- If no actions or transactions are recorded for a player’s character over **2016 blocks**, the system flags the character as **inactive**.
- The character's death is logged on the blockchain, and the player is prompted to **reroll** a new character, following the process of sending a fresh transaction with an OP_RETURN.

This mechanic ensures that the game remains active and dynamic, and it gives players a reason to stay engaged.

## 6. Generating a Leaderboard of Coins

A core feature of *Dungeon Mastr* is the **leaderboard** that tracks the wealth of all players. The leaderboard ranks characters based on their **total coin balance** (including Copper, Silver, and Gold).

### Steps to Generate the Leaderboard:
1. **Track Coin Holdings**: The **Dungeon Mastr** indexer constantly tracks each character’s total coin balance by monitoring Testnet4 transactions and their in-game coin conversions.
2. **Rank by Total Value**: Players are ranked by the total value of their coins in **Copper equivalents**. For example:
   - 1 Gold Coin = 1,000,000 Copper.
   - 1 Silver Coin = 10,000 Copper.
   - 1 Copper Coin = 1 Copper.
3. **Display Leaderboard**: The leaderboard will dynamically update, showing the top characters with the highest total coin value, providing a competitive element for players to accumulate more wealth.

### Example Leaderboard:
| Rank | Player         | Gold | Silver | Copper | Total (Copper Equivalent) |
|------|----------------|------|--------|--------|----------------------------|
| 1    | NostrPlayer123 | 3    | 5      | 200    | 3,050,200 Copper           |
| 2    | HeroKnight77   | 2    | 10     | 500    | 2,105,500 Copper           |
| 3    | MageMasterX    | 1    | 25     | 750    | 1,257,750 Copper           |

This leaderboard adds a sense of prestige and competition, pushing players to gather more coins and climb the ranks.

## Conclusion

*Dungeon Mastr* leverages blockchain technology to create an innovative and transparent character system. Characters are created deterministically from **Nostr IDs** and Testnet4 transactions, while coin gathering and spending are seamlessly integrated into the game. The use of **inactivity-based death** ensures ongoing engagement, and the **leaderboard** tracks and displays the wealthiest adventurers, driving a competitive edge to the game.

For more details on in-game currency, [check out the money page](money).
