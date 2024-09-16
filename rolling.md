# Rolling a Character in Dungeon Mastr

In *Dungeon Mastr*, the process of rolling a character is entirely **deterministic**, driven by the blockchain and your **Nostr identity**. Every stat and characteristic is generated using a combination of your **Nostr public key** and a **Bitcoin Testnet4 transaction**, ensuring that the process is transparent, fair, and verifiable. This page explains how characters are rolled, what data is needed in the transaction, and how stats are generated deterministically.

## 1. Overview of Deterministic Character Rolling

### Key Components:
- **Nostr Public Key**: Your Nostr identity is a unique key that helps define your character.
- **Bitcoin Testnet4 Transaction**: The blockchain transaction serves as the seed for character creation. Specifically, the **block hash** from the transaction is used to generate randomness.
- **UTXO-Based Determinism**: The system uses the **UTXO (Unspent Transaction Output)** model of Bitcoin Testnet4 to ensure that each character is linked to a unique transaction.

This system guarantees that every character rolled is unique, but reproducible, from the combination of your **Nostr ID** and the blockchain transaction.

## 2. Creating the Transaction with OP_RETURN

To roll a new character, you will need to create a **Bitcoin Testnet4 transaction** with an **OP_RETURN** output. The **OP_RETURN** field allows you to store data on the blockchain, which is used in character creation.

### Steps to Create the Transaction:
1. **Generate a Bitcoin Testnet4 Address**: Ensure that you have a **Bitcoin Testnet4** wallet and some **Testnet satoshis**.
2. **Include OP_RETURN Data**: When creating the transaction, include your **Nostr public key** in the OP_RETURN output field. This will link your Nostr identity to the character generation process.
3. **Send the Transaction**: Send a small amount of Testnet satoshis (even 1 satoshi is sufficient) with the OP_RETURN data to a **designated game address**. This transaction will serve as the basis for rolling your character.

### Example OP_RETURN Data:
- Your **Nostr public key**: `npub1examplekey...`
- The OP_RETURN field might contain: 
  ```plaintext
  OP_RETURN "npub1examplekey..."
  ```

Once the transaction is confirmed on the **Bitcoin Testnet4 blockchain**, the **Dungeon Mastr** indexer will automatically detect the transaction and use it to roll your character.

## 3. How Stats Are Generated

The core stats of your character (such as Strength, Dexterity, Constitution, Intelligence, Wisdom, and Charisma) are generated deterministically based on two key inputs:
1. The **block hash** from the Bitcoin Testnet4 transaction.
2. Your **Nostr public key** (from the OP_RETURN field).

### Stat Generation Process:
1. **Hash Combination**: The system combines the **block hash** of the transaction and your **Nostr public key** to create a **random seed**.
   - The **block hash** provides a source of randomness, while the **Nostr public key** ensures that the character is unique to you.
2. **Rolling Stats**: The combined hash is used to simulate rolling dice (e.g., **3d6** for each stat) for each of the following attributes:
   - **Strength**
   - **Dexterity**
   - **Constitution**
   - **Intelligence**
   - **Wisdom**
   - **Charisma**

Each stat is calculated by converting portions of the combined hash into decimal values and applying them to a dice-rolling mechanic (e.g., rolling 3 six-sided dice for each stat).

#### Example:
- **Block Hash**: `00000000000000000007c5ebf7a2c6c64e6c2b08377608f84221560c527ccdd5`
- **Nostr Public Key**: `npub1examplekey...`
- These are combined to form a **random seed**. For example, the first 6 bytes might be used to simulate the roll for Strength: `07c5eb`. This is then converted to a number and applied to a **3d6 roll** mechanic to generate the stat.

### Example of Stat Rolls:
- **Strength**: 14 (rolled from the first 6 bytes of the combined hash)
- **Dexterity**: 12 (next 6 bytes)
- **Constitution**: 16
- **Intelligence**: 10
- **Wisdom**: 13
- **Charisma**: 11

These numbers are deterministic, meaning that if the same Nostr public key and transaction are used, the same stats will always be generated.

## 4. UTXO-Based Determinism

In Bitcoin, transactions are built from **Unspent Transaction Outputs (UTXOs)**. The **UTXO-based system** in *Dungeon Mastr* ties each character’s creation to a unique UTXO, ensuring that:
- Each character is linked to a specific Bitcoin Testnet4 transaction, making it impossible to duplicate or alter characters after creation.
- Characters are fully traceable on the blockchain, as the UTXO provides a permanent record of the transaction used to generate the character.

### How UTXOs Are Used:
- The **UTXO** of the transaction that includes the OP_RETURN is used as the unique identifier for that character.
- Once the character is rolled, the UTXO is marked, and the character is permanently associated with that transaction.

Because of this, every character’s genesis is tied to an immutable transaction, ensuring that no two characters can be created from the same transaction and that each character’s creation is verifiable.

## 5. Character Rerolls

If a character dies or you wish to reroll a new character, you must repeat the process by sending a new **Bitcoin Testnet4 transaction** with a new **OP_RETURN**. This will generate a new block hash and a new random seed for your next character, ensuring that each character is freshly and fairly rolled.

## 6. Verifiability

Because the **block hash** and **Nostr public key** are used to generate the stats deterministically, anyone can:
- Verify the process by inspecting the blockchain transaction and the associated block hash.
- Reproduce the character’s stats by following the same process, ensuring that the character creation is fully transparent and immutable.

## Conclusion

Rolling a character in *Dungeon Mastr* is a seamless and deterministic process, powered by the combination of **blockchain transactions** and your **Nostr identity**. By leveraging the **Bitcoin Testnet4 blockchain**, every character is unique, verifiable, and tied to a specific UTXO, ensuring fairness and transparency in the game.

For more information on how characters progress and interact with the game world, check out the [characters page](characters).
