In this tutorial, CONFETTY was set up on **Windows 11** using **Ubuntu in WSL2**.

## 1. MetaMask

1. Install the MetaMask browser extension:

   ```
   https://chromewebstore.google.com/detail/metamask/nkbihfbeogaeaoehlefnkodbefgpgknn
   ```

---
   - **Seed (ACCOUNTS & KEYS):**
     ```
     control pulse code indoor off imitate uncover lesson fragile isolate fault blast
     ```

>**Info**:  The first generated address is the default `CONFETTY` account and serves as the **Attribute Certifier**. The second, third, fourth, and fifth addresses are used as **Certifiers**.


## 9. Install Ubuntu in WSL2 (Windows 11)

1. Open PowerShell as **Administrator** and run:
   ```
   wsl --install
   ```

2. Start Ubuntu:
   ```
   wsl.exe -d Ubuntu
   ```

3. Choose a username and password.

4. In Ubuntu, run the following commands:

   1. Create a new folder named `Docker` and change directory to it:
      ```
      mkdir Docker
      cd Docker
      ```

   2. Download and install Docker, then pull the MARTSIA image:
      ```
      curl -fsSL https://get.docker.com -o get-docker.sh && \
      sudo sh get-docker.sh && \
      sudo chmod 666 /var/run/docker.sock && \
      docker pull apwbs/martsia:martsia_ethereum
      ```

   3. Deploy the smart contracts (Replace `$path` with the absolute path to your CONFETTY folder):
      ```
      docker run -it --name martsia_ethereum_container --network host \
      -v $path/Confidentiality\ Manager:/MARTSIA-KoB-API \
      006be17f8d0c \
      bash -c "cd /MARTSIA-KoB-API/sh_files && \
      sh deployment.sh; exec bash"
      ```
👉 You're all set!

- [Start testing CONFETTY locally](https://github.com/Process-in-Chains/CONFETTY/wiki/Test-CONFETTY-locally)
- [Test CONFETTY performance locally](https://github.com/Process-in-Chains/CONFETTY/wiki/Test-CONFETTY-performance)



