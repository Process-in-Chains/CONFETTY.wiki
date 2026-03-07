This Wiki page contains the steps to test CONFETTY performance locally through automatic scripts.

Please ensure that you have completed the steps in the [**Requirements, Installation, and Preliminary Operations section**](https://github.com/Process-in-Chains/CONFETTY/wiki/Requirements,-installation-and-preliminary-operations) before proceeding with the tests.

## Overview

The CONFETTY Evaluation Tool runs a series of tests that analyze gas costs and execution times for various process configurations. The tests are described in [this paper](https://arxiv.org/pdf/2412.05737) and they include:
- **X-ray tests** for the number of writing participants, message size, and process size.
- **Synthesis tests** including parallel split, parallel split & join, exclusive split, and exclusive split & join.
- A test with three state-of-the-art processes.

## Initialize the Framework

If your CONFETTY container is not running, execute:
    ```
    docker start confetty_container
    ```

    Then enter the container:

    ```
    docker exec -it confetty_container bash
    ```

At this stage, you should see a terminal prompt as `root` inside the container.

Now execute:

    ./test_init.sh

This script automatically performs the following operations:

- Starts the local blockchain **Ganache** with predefined accounts.
- Starts **MongoDB** to store server information.
- Deploys the **CONFETTY smart contracts** on the blockchain.
- Starts **IPFS**.
- Builds and starts the frontend server **Tomcat**.

## Python Tests

To execute the Python scripts, open another console in the Docker container:

    docker exec -it confetty_container bash

Then change directory to **Evaluation Tool**:

    cd CONFETTY/Evaluation\ Tool

Here you will find the `test_Auto.py` script. This script will:

- Generate the required JSON test inputs.
- Start the confidentiality API.
- Execute each test case 5 times.
- Create two Excel files in the `table_Output` folder:
  - `costs.xlsx` for gas cost measurements.
  - `timings.xlsx` for execution time measurements.

The following section lists the possible tests to execute.

### Test Cases

1. **Number of Writing Participants X-ray Test (2 to 10 participants):**

   ```bash
   python3.7 test_Auto.py -t1
   ```

2. **Message Size Dimension X-ray Test (x1 to x9):**

   ```bash
   python3.7 test_Auto.py -t2
   ```

3. **Process Size Dimension X-ray Test (x1 to x10):**

   ```bash
   python3.7 test_Auto.py -t3
   ```

4. **Parallel Split Synth Test (x1 to x10):**

   ```bash
   python3.7 test_Auto.py -t4
   ```

5. **Parallel Split and Join Synth Test (x1 to x10):**

   ```bash
   python3.7 test_Auto.py -t5
   ```

6. **Exclusive Split Synth Test (x1 to x10):**

   ```bash
   python3.7 test_Auto.py -t6
   ```

7. **Exclusive Split and Join Synth Test (x1 to x10):**

   ```bash
   python3.7 test_Auto.py -t7
   ```

8. **Three State-of-the-Art Processes Test:**

   ```bash
   python3.7 test_Auto.py -t8
   ```

9. **Default Execution:**

   Without any `-t` input, the script will execute 5 times the default X-ray Test:

   ```bash
   python3.7 test_Auto.py
   ```

10. **Execute All Tests Together:**

    Run the following command to execute all tests sequentially.  
    **Note:** This process will take approximately **3 hours** (i7-13700h, 32 GB RAM).

    ```bash
    python3.7 test_Auto.py; python3.7 test_Auto.py -t1; python3.7 test_Auto.py -t2; python3.7 test_Auto.py -t3; python3.7 test_Auto.py -t4; python3.7 test_Auto.py -t5; python3.7 test_Auto.py -t6; python3.7 test_Auto.py -t7; python3.7 test_Auto.py -t8
    ```
