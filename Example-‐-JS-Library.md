**JavaScript Library Usage Example with Next.js**

The "genie-nextjs-example" project demonstrates how to integrate the Genie library with a Next.js application. This example is pivotal for developers who want to use Genie in a modern web application context. Below is an overview of the project setup and key dependencies:

- **Project Details:**
    - **Name:** **`genie-nextjs-example`**
    - **PackageManager:** Yarn (v4.0.0)
- **Key Dependencies:**
    - **`@genie-web3/svm-integration`**: The core Genie library for Solana blockchain interactions.
    - Next.js related dependencies (**`@babel/runtime`**, **`next`**, etc.) for building a server-side rendered React application.
    - Solana and Metaplex related libraries (**`@solana/spl-token`**, **`@metaplex-foundation/js`**, etc.) for blockchain interactions.
    - Additional dependencies for enhanced functionality and integration.
- **Integration Highlights:**
    - This example illustrates how to set up a Next.js application with the Genie library.
    - It demonstrates the integration of blockchain functionalities into a React-based web application.
    - The example can be used as a template or reference for developers looking to build web applications with Genie and Solana blockchain functionalities.
    

**Integration of Genie in a Next.js Application**

Within the context of a Next.js application, the **`genie.ts`** module in the **`genie-nextjs-example`** project showcases the practical use of the Genie library. Here's an overview of how the **`Genie`** class is utilized:

- **Module Overview (`genie.ts`):**
    - This module exports a function **`getGenie`** that initializes and returns an instance of the **`Genie`** class.
    - It demonstrates the process of creating and initializing the **`Genie`** instance using environment variables for configuration.
- **Key Components:**
    - **Keypair Generation:**
        - Uses **`Keypair.fromSecretKey`** to create keypairs for the authority and payer from secret keys defined in environment variables.
    - **Program ID and Endpoint:**
        - Retrieves the program ID and Solana endpoint from environment variables.
    - **Genie Initialization:**
        - Creates a new instance of **`Genie`** with the generated keypairs, program ID, and endpoint.
        - Calls the **`initialize`** method on the **`Genie`** instance to prepare it for use.
- **Environment Variables:**
    - The module relies on environment variables (**`PAYER_KEY`**, **`GENIE_PROGRAM_ID`**, **`SOLANA_ENDPOINT`**, **`GENIE_AUTHORITY`**) for sensitive information, which is a common and secure practice in web development.
- **Error Handling:**
    - The function includes error handling to capture and throw any initialization errors.

**Using Genie in Next.js API Routes**

The **`route.ts`** file in the **`genie-nextjs-example`** project exemplifies how to create and use a Next.js API route to interact with the Genie library, specifically for profile initialization. This is a practical example for developers to understand how to integrate Genie functionalities into server-side APIs in a Next.js application. Here's an overview of the API route:

- **Route Overview (`route.ts`):**
    - This API route defines a **`POST`** function to handle the initialization of a Genie profile.
    - It utilizes the **`Profile`** class from the **`@genie-web3/svm-integration`** library.
- **Functionality:**
    - **Request Handling:**
        - Parses the JSON body from the request to extract the **`initialAuth`** key.
    - **Profile Initialization:**
        - Retrieves the Genie instance using **`getGenie`**.
        - Initializes a **`Profile`** instance with the **`initialAuth`** public key.
        - Calls the **`initialize`** method of the **`Profile`** class, passing the **`initialAuth`** keypair.
    - **Response:**
        - On successful initialization, the function returns a JSON response with the transaction ID and the profile key.
        - In case of an error, it returns a JSON response indicating failure, along with the error details.
- **Key Components:**
    - Uses **`Keypair.fromSecretKey`** to create the keypair for **`initialAuth`**.
    - Demonstrates the integration of Genie's profile management within a server-side API.
- **Error Handling:**
    - Includes error handling to capture and respond to any issues during profile initialization.
    

The **`route.ts`** file under the **`inbox/initialize`** directory in the **`genie-nextjs-example`** project illustrates how to create a Next.js API route for initializing an Inbox account using Genie's functionalities. This is a practical example for developers who wish to integrate Genie's Inbox functionalities into server-side APIs of a Next.js application. Here's an overview of the API route:

- **Route Overview (`route.ts`):**
    - This API route defines a **`POST`** function to handle the initialization of an Inbox account.
    - It uses the **`Inbox`** class from the **`@genie-web3/svm-integration`** library.
- **Functionality:**
    - **Request Handling:**
        - Parses the JSON body from the request to obtain **`initialAuth`**, **`platform`**, and **`primaryKey`**.
    - **Inbox Initialization:**
        - Retrieves the Genie instance using **`getGenie`**.
        - Initializes an **`Inbox`** instance with the **`initialAuth`** public key.
        - Calls the **`initialize`** method of the **`Inbox`** class, passing necessary parameters.
    - **Response:**
        - On successful initialization, the function returns a JSON response with the transaction ID and the inbox key.
        - In case of an error, it returns a JSON response indicating failure, along with the error details.
- **Key Components:**
    - Uses **`Keypair.fromSecretKey`** to create the keypair for **`initialAuth`**.
    - Demonstrates how to integrate Genie's inbox management within a server-side API.
- **Error Handling:**
    - Robust error handling to capture and respond to issues during inbox initialization.

The **`route.ts`** file under the **`inbox/registerOwner`** directory in the **`genie-nextjs-example`** project showcases the creation of a Next.js API route for registering the owner of an Inbox account using Genie's functionalities. This example is significant for developers aiming to integrate advanced Genie features into server-side APIs of Next.js applications. Here's an overview of the API route:

- **Route Overview (`route.ts`):**
    - Defines a **`POST`** function to handle the owner registration of an Inbox account.
    - Utilizes the **`Inbox`** class from the **`@genie-web3/svm-integration`** library.
- **Functionality:**
    - **Request Handling:**
        - Parses the JSON body from the request to obtain **`initialAuthInbox`** and **`initialAuthProfile`**.
    - **Owner Registration:**
        - Retrieves the Genie instance using **`getGenie`**.
        - Creates an **`Inbox`** instance with the **`initialAuthInbox`** public key.
        - Calls the **`registerOwner`** method on the **`Inbox`** instance, passing the necessary keypairs.
    - **Response:**
        - On successful registration, returns a JSON response with the transaction ID.
        - In case of an error, returns a JSON response indicating failure, along with the error message.
- **Key Components:**
    - Uses **`Keypair.fromSecretKey`** for creating keypairs from secret keys.
    - Showcases integration of Genie's inbox owner registration within a server-side API.
- **Error Handling:**
    - Incorporates error handling to capture and respond to issues during the registration process.

The **`route.ts`** file in the **`inbox/getTokens`** directory of the **`genie-nextjs-example`** project demonstrates creating a Next.js API route for retrieving tokens associated with an Inbox account using Genie's functionalities. This example is important for developers aiming to integrate Genie's blockchain interaction features into server-side APIs of Next.js applications. Here's an overview of the API route:

- **Route Overview (`route.ts`):**
    - Defines a **`POST`** function to handle the retrieval of tokens from an Inbox account.
    - Utilizes the **`Inbox`** class from the **`@genie-web3/svm-integration`** library.
- **Functionality:**
    - **Request Handling:**
        - Parses the JSON body from the request to obtain **`initialAuth`**.
    - **Token Retrieval:**
        - Retrieves the Genie instance using **`getGenie`**.
        - Creates an **`Inbox`** instance with the **`initialAuth`** public key.
        - Calls the **`getTokens`** method on the **`Inbox`** instance to fetch the token list.
    - **Response:**
        - On successful retrieval, returns a JSON response with the list of tokens.
        - In case of an error, returns a JSON response indicating failure, along with the error message.
- **Key Components:**
    - Uses **`Keypair.fromSecretKey`** for creating the keypair from a secret key.
    - Demonstrates the process of retrieving token information using Genie's inbox functionalities within a server-side API.
- **Error Handling:**
    - Robust error handling to capture and respond to any issues during token retrieval.
    

The **`route.ts`** file under the **`inbox/getNfts`** directory in the **`genie-nextjs-example`** project showcases how to create a Next.js API route for fetching NFTs associated with an Inbox account using Genie's capabilities. This example is crucial for developers who want to integrate blockchain interaction features, particularly for NFTs, into server-side APIs of Next.js applications. Here's an overview of the API route:

- **Route Overview (`route.ts`):**
    - Defines a **`POST`** function to handle the retrieval of NFTs from an Inbox account.
    - Utilizes the **`Inbox`** class from the **`@genie-web3/svm-integration`** library.
- **Functionality:**
    - **Request Handling:**
        - Parses the JSON body from the request to obtain **`initialAuth`**.
    - **NFT Retrieval:**
        - Retrieves the Genie instance using **`getGenie`**.
        - Creates an **`Inbox`** instance with the **`initialAuth`** public key.
        - Calls the **`getNfts`** method on the **`Inbox`** instance to fetch the NFT list.
    - **Response:**
        - On successful retrieval, returns a JSON response with the list of NFTs.
        - In case of an error, returns a JSON response indicating failure, along with the error message.
- **Key Components:**
    - Uses **`Keypair.fromSecretKey`** for creating the keypair from a secret key.
    - Demonstrates how to retrieve NFT information using Genie's inbox functionalities within a server-side API.
- **Error Handling:**
    - Includes error handling to capture and respond to any issues during the NFT retrieval process.
    

The **`route.ts`** file in the **`inbox/sendToken`** directory of the **`genie-nextjs-example`** project provides a practical example of creating a Next.js API route for executing token transactions using Genie's capabilities. This example is particularly useful for developers looking to incorporate blockchain transaction features into server-side APIs of Next.js applications. Here's an overview of the API route:

- **Route Overview (`route.ts`):**
    - Defines a **`POST`** function to handle sending tokens from an Inbox account.
    - Employs the **`Inbox`** class from the **`@genie-web3/svm-integration`** library.
- **Functionality:**
    - **Request Handling:**
        - Parses the JSON body from the request to obtain **`initialAuthInbox`**, **`initialAuthProfile`**, **`mint`**, **`receiver`**, and **`amount`**.
    - **Token Sending:**
        - Retrieves the Genie instance using **`getGenie`**.
        - Creates an **`Inbox`** instance with the **`initialAuthInbox`** public key.
        - Calls the **`sendToken`** method on the **`Inbox`** instance, passing the necessary parameters for the token transaction.
    - **Response:**
        - On successful transaction, returns a JSON response with the transaction ID.
        - In case of an error, returns a JSON response indicating failure, along with the error message.
- **Key Components:**
    - Uses **`Keypair.fromSecretKey`** and **`PublicKey`** to create necessary keypairs and public keys.
    - Illustrates the process of conducting token transactions using Genie's inbox functionalities within a server-side API.
- **Error Handling:**
    - Robust error handling to capture and respond to any issues during the token sending process.