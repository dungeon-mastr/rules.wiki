# Technical Overview

*Dungeon Mastr* leverages cutting-edge technologies to create a seamless blend of traditional role-playing mechanics with blockchain-driven determinism and transparency. This page outlines some of the core technologies that power the game.

## 1. **Bitcoin Testnet4 Blockchain**

The game is deeply integrated with the **Bitcoin Testnet4 blockchain**. Every major event, from character creation to combat outcomes, is tied to a **blockchain transaction**. This ensures that the game is:
- **Verifiable**: All in-game actions can be traced back to blockchain transactions.
- **Immutable**: Once an action is recorded on the blockchain, it cannot be altered.
- **Decentralized**: The use of the blockchain allows the game to function without reliance on a centralized authority.

The **block hash** of each transaction is used to generate entropy for in-game actions, such as combat rolls and character generation. The blockchain also serves as a public ledger, enabling players to inspect and verify the game state at any time.

## 2. **Nostr Protocol**

*Nostr* is used to represent player identities in the game. Each player’s **Nostr public key** serves as a unique identifier, tying their actions and character to their cryptographic identity. This makes character creation and progression both secure and transparent.

By utilizing the **Nostr public key**, the game ensures that every character is:
- **Uniquely identifiable**.
- **Deterministically generated** from the player’s identity and the blockchain transaction data.

## 3. **UTXO Model**

The game uses Bitcoin’s **UTXO (Unspent Transaction Output)** model for handling character creation and progression. Each character is tied to a specific UTXO, and all significant in-game events (such as gaining coins or completing challenges) are logged through UTXO transactions.

- This ensures that every action is traceable to a real transaction, providing a permanent and public record of the game’s history.
- UTXO-based determinism ensures that characters and their stats are unique and immutable, with a clear link to their creation transaction.

## 4. **OP_RETURN and Metadata Storage**

In Bitcoin, the **OP_RETURN** field allows small amounts of data to be stored on the blockchain. In *Dungeon Mastr*, this field is used to encode important information such as:
- **Nostr public keys** (for linking player identities).
- **Game-specific metadata**, such as character creation requests or battle agreements.

The use of **OP_RETURN** enables decentralized storage of key game events, ensuring that all critical data is publicly accessible and immutable.

## 5. **Indexing the Game World**

The game world is indexed using an open-source indexer that scans the **Bitcoin Testnet4 blockchain** for relevant transactions. This allows the game to track and update the state of characters, combat, and coins in real-time, ensuring consistency across the game.

Anyone can run their own **indexer** to observe the game world. This creates a decentralized way to track the game, providing full transparency and enabling third-party verification of the game’s state.

For details on how to run your own indexer, check out the [Indexer page](Indexer).

---

*Nostr IDs, blockchain transactions, UTXOs*, and more come together in *Dungeon Mastr* to create an innovative, secure, and verifiable gaming experience. With open access to the blockchain data and the ability to index the game world yourself, *Dungeon Mastr* brings a new level of transparency to role-playing games.

