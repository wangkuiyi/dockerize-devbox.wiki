## The Challenge

Consider that I have two computers, an MacBook Pro (MBP) from the company I work for and my own iMac.  The company's policy requires that source code doesn't go out of the MBP, but I want to use the iMac with a 5K display and Kinesis keyboard as my development computer.

## The Solution

With DevBox, I can run a Docker container on MBP and Visual Studio Code on iMac.  The Remote Development extension of Visual Studio Code can SSH into the Docker container on MBP from the iMac.  I can enjoy all compiler, linter, pre-commit hooks installed in the container.

This setting maps the source code on MBP into the container.  I edit the source code from Visual Studio Code running on the iMac.

## The Tutorial

1. On MBP, check out the source code into an arbitrary directory, say, `~/work`.

1. On MBP, enable the SSH service following this [guide](https://support.apple.com/zh-cn/guide/mac-help/mchlp1066/mac).

1. On MBP, make sure you installed Docker.  You might want to follow this [guide](https://docs.docker.com/get-docker/).

1. Open a Terminal window, type the following command to download the pre-built Docker image.
   ```bash
   docker pull cxwangyi/devbox
   ```

1. In the Terminal windows, type the following command to run the Docker image.
   ```
   docker run --rm -d --name dev -p 2222:22 \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -v $HOME/.ssh:/home/a/.ssh \
    -v $HOME/work:/home/a/work \
    cxwangyi/devbox
   ```

1. Confirm this container is running by typing the following command to SSH into it.
   ```bash
   ssh a@localhost -p 2222
   ```
   If it prompts for a password, it is `a`.  You should be able to run the command `sudo docker version` in the SSH session to check the Docker version on MBP.  Feel free to type `exit` and quit the SSH session.

1. On iMac, check if you can SSH to the container running on the MBP by opening a Terminal window and type the following command:
   ```bash
   ssh a@192.168.1.8 -p 2222
   ```
   My MBP has the IP address 192.168.1.8. You might want to use yours.

1. On iMac, I need to install and open the Visual Studio Code.

1. If you have not installed the Remote Development extension, install it from the Extension Marketplace.  You might want to check this [guide](https://code.visualstudio.com/docs/editor/extension-gallery).

1. In Visual Studio Code, open and edit your `~/.ssh/config` file and add the following section.
   ```text
   Host docker
      UseKeychain yes
      HostName 192.168.1.8
      User a
      Port 2222
   ```
   Again, 192.168.1.8 is the IP address of my MBP.  You might want to use yours.

1. In Visual Studio Code, type F1 or Cmd-Shift-P to open the command prompt and type "Remote-SSH: Connect to...".  Choose the hostname `docker`, as listed in the above `~/.ssh/config` file section. Visual Studio Code would open a new window, which connects to the container via SSH.

1. In Visual Studio Code, type Ctrl-Shift-\` to open the Terminal window, where you can type commands like `git status` to check the clone of your Git project residing on the MBP and mapped into the container.

1. In Visual Studio Code, type Cmd-O to open a directory or file residing on the MBP and mapped into the container.