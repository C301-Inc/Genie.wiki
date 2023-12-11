**Discord Third-Party Bot Functionality**

Genie's integration with Discord includes a bot that allows users to interact with blockchain functionalities directly from the Discord platform. Below is an overview of the commands and logic implemented in the Discord bot:

- **Basic Assumptions for All Commands:**
    - If a user does not have a social account, the bot will prompt to use **`!register`**.
    - If someone mentions a user in a command who doesn't have a social account, the bot will automatically create a social account and the corresponding SNS's Inbox Wallet for that user.
    - Public and private key pairs are generated in the backend.
    - Feedback messages are delivered in an instance channel created by Genie Bot specifically for the receiver, instead of DMs.
- **!guide**
    - Replies with a list and description of Genie bot commands.
- **!register**
    - Handles various scenarios whether the user has neither, only a Social Account, or both a Social Account and an Inbox Wallet.
- **!dashboard**
    - Shows all assets and quantities in the Social Account's linked Inbox Wallets.
    - Retrieves and registers new assets not in the database.
    - Displays the transaction history of linked Inbox Wallets.
- **!send (token & nft)**
    - Facilitates sending tokens or NFTs to another user's Inbox Wallet.
    - Handles asset registration, user verification, and transaction processes.
- **!withdraw**
    - Enables withdrawing assets from an Inbox Wallet to an external wallet address.
    - Covers the transmission process and feedback for both successful and failed transactions.