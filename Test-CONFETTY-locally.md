This Wiki page contains the steps to test CONFETTY locally.

Please ensure that you have completed the steps in the [**Requirements, Installation, and Preliminary Operations section**](https://github.com/Process-in-Chains/CONFETTY/wiki/Requirements,-installation-and-preliminary-operations) before proceeding with the tests.

## MetaMask Installation

1. Install the MetaMask browser extension:

    ```
    https://metamask.io/download
    ```

2. After the installation:
   - Pin the MetaMask extension to the browser toolbar (to facilitate its use).
   - Open MetaMask.
   - Click **"I have an existing wallet"**.
   - Select **"Import using Secret Recovery Phrase"**.

3. Use the following **Secret Recovery Phrase**:

    ```
    control pulse code indoor off imitate uncover lesson fragile isolate fault blast
    ```

    > **Note:** Later, Ganache will be started using the same Secret Recovery Phrase. This ensures that the accounts generated in MetaMask match those funded with ETH in the local blockchain.

4. Set up a password, complete the setup, and open the wallet.

You will see a list of generated accounts. In the CONFETTY framework they are used as follows:

- **Account 0**: Default CONFETTY account, used as the **Attribute Certifier**.
- **Accounts 1–4**: Used as **Certifiers**.
- **Accounts from 5 onward** can be used as participants. In this setup, based on the running example described in the paper, the following accounts are used (as indicated by the labels in parentheses):

  - **Account 6** → Radiology  
  - **Account 7** → Patient  
  - **Account 8** → Ward  
  - **Account 9** → Insurance

## Initialize the Framework

If your CONFETTY container is not running, execute:

```
docker start confetty_container
```

```
docker exec -it confetty_container bash
```

At this stage, you should see a terminal prompt as `root` inside the container.

Now execute:

    ./web_init.sh

This script automatically performs the following operations:

- Starts the local blockchain **Ganache** with predefined accounts.
- Starts **MongoDB** to store server information.
- Deploys the **CONFETTY smart contracts** on the blockchain.
- Starts **IPFS**.
- Builds and starts the frontend server **Tomcat**.
- Starts APIs required to communicate with the Confidentiality Interface.