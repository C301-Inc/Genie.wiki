**Solana Smart Contracts in Genie**

- **Overview:** Introduction to the role of Solana smart contracts in the Genie ecosystem.
- **Core Components of Solana Smart Contracts:**
    
    **1. Genie Account**
    
    - **Purpose:** The Genie Account is a crucial component serving as the overarching administrator within the system. It plays a key role in managing and distinguishing between various blockchain accounts used within Genie.
    - **Functionality:**
        - It contains information related to the administrator key, which is essential for overseeing the entire system.
        - It holds details necessary for differentiating blockchain accounts within the system, ensuring smooth operation and proper account management.
    - **Integration:** Explanation of how the Genie Account interacts with other components of the system, such as the backend, the JavaScript library, and third-party bots.
    
    **2. Social Account**
    
    - **Purpose:** The Social Account is a pivotal component that stores user information, particularly focusing on bridging users' Web 2.0 identities with their blockchain activities.
    - **Functionality:**
        - It maintains a list of blockchain accounts authorized to conduct blockchain activities related to the user's Social Account.
        - Users can add their wallets to the Social Account's authority key list, enabling the integration of their existing blockchain identities with the Social Account.
        - This account acts as a critical hub where Web 2 platform interactions and users' blockchain activities intersect.
    - **Integration:** Description of how the Social Account collaborates with other Genie components, like the backend, the JavaScript library, and third-party bots, to facilitate this bridge between Web 2 and Web 3 interactions.
    
    **3. Inbox Account**
    
    - **Purpose:** The Inbox Account is a unique account directly associated with a user's Web 2.0 platform account, ensuring a one-to-one correspondence.
    - **Functionality:**
        - Each Web 2.0 platform account, such as a Discord account, has a uniquely corresponding Inbox Account, which only exists in one instance and can only be created by the account's owner.
        - The Inbox Account can be registered or deregistered with a Social Account. Once registered, the blockchain assets within the Inbox Account are managed solely by the authority keys listed in the associated Social Account.
        - It acts as a literal 'inbox' for receiving assets on Web 2.0 platforms, hence the name.
    - **Integration:** Discussion on how the Inbox Account interfaces with other components of Genie, particularly in terms of asset management and the linking of Web 2.0 and blockchain identities.
- **Interaction with Other Components:** Detailed explanation of how these smart contracts interact with other parts of Genie, such as the backend and the JavaScript library.
- **Use Cases:** Specific examples or scenarios highlighting the importance and functionality of the Solana smart contracts within Genie.