**Database Schema Overview**

The Genie backend uses a Django-based database schema, organized into several key areas: Accounts, Blockchain, SNS (Social Networking Services), and Track. Each area contains tables with fields that are crucial for the operation of Genie. Below is an overview of each table and its fields:

1. **Accounts**
    - **SocialAccount**
        - **`pub_key`**: The public key (Char, required).
        - **`secret_key`**: The secret key (Char, required).
        - **`nickname`**: The user's nickname (Char).
        - **`lastfm_id`**: ID for LastFM integration (if applicable).
        - **`did_connect_lastfm`**: Boolean indicating LastFM connection status.
    - **Inbox**
        - **`pub_key`**: The public key (Char, required).
        - **`secret_key`**: The secret key (Char, required).
        - **`account`**: Foreign Key to the account (required).
        - **`network`**: Foreign Key to the network (required).
        - **`sns`**: Foreign Key to the SNS (required).
2. **Blockchain**
    - **Network**
        - **`name`**: The name of the network (Char, required).
    - **Coin**
        - **`network`**: Foreign Key to the network (required).
        - **`name`**: Name of the coin (Char, required).
        - **`ticker`**: Ticker symbol, unique (Char, required).
        - **`mint_address`**: Minting address, unique (Char, required).
    - **Collection**
        - **`network`**: Foreign Key to the network (required).
        - **`name`**: Collection name (Char, required).
        - **`mint_address`**: Minting address (Char, required).
    - **NFT**
        - **`network`**: Foreign Key to the network (required).
        - **`name`**: NFT name (Char, required).
        - **`mint_address`**: Minting address (Char, required).
        - **`collection`**: Foreign Key to the collection.
    - **NFTTransactionHistory**
        - **`from_inbox`**: Foreign Key, sender's inbox (required).
        - **`to_inbox`**: Foreign Key, receiver's inbox (required).
        - **`tx_hash`**: Transaction hash (Char, required).
        - **`server`**: Foreign Key to the server.
        - **`nft`**: Foreign Key to the NFT (required).
    - **CoinTransactionHistory**
        - **`from_inbox`**: Foreign Key, sender's inbox (required).
        - **`to_inbox`**: Foreign Key, receiver's inbox (required).
        - **`tx_hash`**: Transaction hash (Char, required).
        - **`server`**: Foreign Key to the server.
        - **`coin`**: Foreign Key to the coin (required).
        - **`amount`**: Transaction amount (Char, required).
3. **SNS**
    - **SNS**
        - **`name`**: Name of the social networking service (Char, required).
    - **SNSConnectionInfo**
        - **`account`**: Foreign Key to the account (required).
        - **`SNS`**: Foreign Key to the SNS (required).
        - **`handle`**: User handle (Char, required).
        - **`discriminator`**: Additional identifier (Char).
    - **Server**
        - **`SNS`**: Foreign Key to the SNS (required).
        - **`name`**: Server name (Char, required).
    - **ServerHistory**
        - **`server`**: Foreign Key to the server (required).
        - **`date`**: Date of record (Date, required).
        - **`member_count`**: Number of members (Integer).
        - **`daily_chat_count`**: Daily chat count (Integer).
4. **Track**
    - **Artist**
        - **`name`**: Artist name (Char, required).
    - **Album**
        - **`artist`**: Foreign Key to the artist (required).
        - **`title`**: Album title (Char, required).
    - **Track**
        - **`artist`**: Foreign Key to the artist (required).
        - **`title`**: Track title (Char, required).
        - **`is_live`**: Boolean indicating if the track is live (required).