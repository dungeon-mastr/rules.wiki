```md
# Indexer

The *Dungeon Mastr* indexer is a core part of the decentralized infrastructure that allows anyone to track the game world in real-time. By running your own indexer, you can observe the entire game state, including character creation, combat outcomes, and transactions related to in-game events. The indexer continuously monitors the **Bitcoin Testnet4 blockchain** and processes relevant transactions, ensuring transparency and verifiability of the game.

## 1. Running the Indexer

To run your own indexer, you'll need to connect to the **Bitcoin Testnet4 blockchain** and monitor for specific transactions that use **OP_RETURN** to interact with the game.

### Basic Requirements:
- A **Bitcoin Testnet4 full node** or access to one.
- A tool or script to scan for transactions that include **OP_RETURN** data relevant to *Dungeon Mastr*.
- The ability to process and interpret blockchain data to track the game world (character creation, coin movements, etc.).

### Steps to Set Up:
1. **Download the Indexer Script**: You can use or modify an existing open-source indexer to scan for **OP_RETURN** transactions on the **Bitcoin Testnet4**. The indexer will look for specific OP_RETURN rules (outlined below) to parse the game-related data.
   
2. **Monitor Specific Addresses**: The indexer tracks game-related addresses (such as the character creation address) and parses transactions that interact with these addresses.

3. **Parse OP_RETURN Data**: The indexer extracts the OP_RETURN data, which contains important information like player **Nostr public keys** and game events. It also monitors the UTXO of transactions that affect in-game elements, such as combat and coin accumulation.

4. **Store and Update Game State**: Once the relevant blockchain data is indexed, the indexer stores it in a local database or cache, allowing you to monitor the state of the game world.

5. **Verification**: The indexer also allows you to verify in-game events by cross-referencing them with the blockchain, ensuring that all transactions are valid and immutable.

## 2. Character Creation and OP_RETURN Rules

In *Dungeon Mastr*, character creation is driven by a **Bitcoin Testnet4 transaction** that includes a specific **OP_RETURN** field. The **OP_RETURN** data encodes the player's **Nostr public key**, which is used to generate the character deterministically.

### Character Creation Rule:
1. The player sends a transaction with **1 satoshi** to the game’s designated character creation address.
2. The transaction must include an **OP_RETURN** output that encodes the player's **Nostr public key** and a simple **character creation command**. The format is as follows:

   **OP_RETURN Format for Character Creation**:
   ```plaintext
   OP_RETURN "DUNGEONMASTR CREATE <NostrPublicKey>"
   ```

   - `DUNGEONMASTR`: The identifier for the game.
   - `CREATE`: The command to create a character.
   - `<NostrPublicKey>`: The player’s Nostr public key, used to deterministically generate the character’s stats.

   Example OP_RETURN:
   ```plaintext
   OP_RETURN "DUNGEONMASTR CREATE npub1examplekey..."
   ```

3. Once the transaction is confirmed on the Bitcoin Testnet4 blockchain, the **block hash** and **Nostr public key** are combined to generate the character’s stats deterministically.

4. The indexer detects this transaction, parses the OP_RETURN data, and records the new character in the game world.

### Rule for OP_RETURN Usage:
- The OP_RETURN data must always start with the identifier `"DUNGEONMASTR"`.
- The second argument must specify the action, such as `"CREATE"` for character creation.
- The third argument must contain the **Nostr public key** of the player generating the character.
- Transactions that do not follow this format will be ignored by the indexer.

## 3. Indexing Combat and In-Game Events

The indexer also tracks other important game events, including:
- **Combat Initiation**: When two players or a player and an NPC agree to fight, the transaction that formalizes the combat is monitored by the indexer. The transaction hash is used to generate entropy for combat rolls.
- **Coin Accumulation**: When a player gains or loses coins, the transaction is parsed, and the in-game balance is updated accordingly.
- **Inactivity Tracking**: The indexer monitors for inactivity (over 2016 blocks) and marks characters as dead if they fail to act within this time frame.

### Combat Example:
1. Players agree to fight by sending a **combat initiation transaction** to a designated combat address.
2. The OP_RETURN field for combat might look like this:
   ```plaintext
   OP_RETURN "DUNGEONMASTR COMBAT <Player1NostrKey> <Player2NostrKey>"
   ```

3. The indexer detects this transaction and records the combat event.
4. The **transaction hash** is used to generate randomness (e.g., attack rolls) to determine the outcome of the combat.

## 4. Verifiability and Open Access

The indexer provides a fully verifiable and decentralized way to monitor the game. Anyone can run their own indexer and cross-check the results with the public blockchain, ensuring that:
- **All game events are transparent**.
- **No tampering** is possible, as all events are tied to immutable blockchain data.
- **Player actions and progress** can be tracked in real-time by anyone.

## Conclusion

Running your own **Dungeon Mastr** indexer allows you to be a part of the decentralized infrastructure that powers the game. By monitoring transactions, parsing OP_RETURN data, and tracking UTXOs, you can observe and verify every event in the game world. With the game’s transparent and verifiable blockchain mechanics, anyone can be part of the journey and ensure the integrity of the game.

For more information about the technical details of how the game operates, check out the [Technical page](Technical).
```