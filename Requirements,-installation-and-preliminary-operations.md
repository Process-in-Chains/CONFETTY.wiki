All the following steps have been tested on a machine running with the Linux distribution Ubuntu.

## Install Docker

First, download Docker. Run:
```terminal
curl -fsSL https://get.docker.com -o get-docker.sh
```
Then install it:
```terminal
sudo sh get-docker.sh
```

(alternatively, you can install Docker using the APT sources as described on the [Docker website](https://docs.docker.com/engine/install/)).

Next, run:
```terminal
sudo chmod 666 /var/run/docker.sock
```

> **Note:** The command above gives all users permission to access Docker. A more common and safer approach is to add your user to the Docker group.

## Download and run the CONFETTY container

Download the Docker image for CONFETTY stored 
at the [Docker Hub](https://hub.docker.com/repository/docker/michelekryston/confetty/general) with the command:
```terminal
docker pull michelekryston/confetty:latest
```

After that, start a container from the downloaded image. To do this, run:
```terminal
docker run -it --name confetty_container --network host michelekryston/confetty:latest bash
```
At this stage, you should see a prompt as `root` inside the container.

> **Note:**  
> To run a previously created container again, execute `docker start confetty_container`, then run `docker exec -it confetty_container bash`.  
> This allows you to open multiple independent consoles within the same container.

---

👉 You're all set!

- [Start testing CONFETTY locally](https://github.com/Process-in-Chains/CONFETTY/wiki/Test-CONFETTY-locally)
- [Test CONFETTY performance locally](https://github.com/Process-in-Chains/CONFETTY/wiki/Test-CONFETTY-performance)



