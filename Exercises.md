# Exercises

<details>


<summary>Exercise 1: Linux Mint Virtual Machine</summary>
<br>


Create a Linux Mint Virtual Machine on your computer. Check the distribution, which package manager it uses (yum, apt, apt-get). Which CLI editor is configured (Nano, Vi, Vim). What software center/software manager it uses. Which shell is configured for your user.

---

Download and install UTM (VirtualBox does not yet run on Apple M2) from
- https://mac.getutm.app/

Download linuxmint-21.1-cinnamon-64bit.iso from
- https://linuxmint.com/download.php

Installation Guide:
- https://linuxmint-installation-guide.readthedocs.io/en/latest/

Start UTM and create new VM based on downloaded .iso file. => Cannot start the OS

Try installing Ubuntu.

Download Ubuntu 22.04.1 LTS Server for ARM from
- https://cdimage.ubuntu.com/releases/22.04/release/ubuntu-22.04.1-live-server-arm64.iso

Installation Guide (from https://docs.getutm.app/guides/ubuntu/):

- Open UTM and click the “+” button to open the VM creation wizard.
- Select “Virtualize”.
- Select “Linux”.
- Click “Browse” and select the Ubuntu Server ISO downloaded from the link above. Press “Next” to continue.
- Pick the amount of RAM and CPU cores you wish to give access to the VM. Press “Next” to continue.
- Specify the maximum amount of drive space to allocate. Press “Next” to continue.
- If you have a directory you want to mount in the VM, you can select it here. Alternatively, you can skip this and select the directory later from the VM window’s toolbar. The shared directory will be available after installing SPICE tools (see below). Press “Next” to continue.
- Press “Save” to create the VM and press the Run button to start the VM.
- Go through the Ubuntu installer. If the reboot fails, you can manually quit the VM, unmount the installer ISO, and start the VM again to boot into your new installation.

<br>

If you installed Ubuntu Server, then at the end of the installation, you will not have any GUI. To install Ubuntu Desktop, log in and run:

```console
$ sudo apt update 

$ sudo apt install ubuntu-desktop 

$ sudo reboot
```
</details>


---
<details>

<summary>Exercise 2: Bash Script - Install Java</summary>

<br>
Write a bash script using Vim editor that installs the latest java version and checks whether java was installed successfully by executing a
`java -version` command.

<br>

After installation command, it checks 3 conditions:

1. whether java is installed at all
2. whether an older Java version is installed (java version lower than 11)
3. whether a java version of 11 or higher was installed

<br>
It prints relevant informative messages for all 3 conditions. Installation was successful if the 3rd condition is met and you have Java version 11 or higher available.


</details>

---

script:

```console
#!/bin/bash

function installation_needed {
  java_version=$(java -version 2>&1 >/dev/null | grep "java version\|openjdk version" | awk '{print $3}')
  java_version_short=$(java -version 2>&1 >/dev/null | grep "java version\|openjdk version" | awk '{print substr($3,2,2)}')

  if [[ "$java_version" = "" ]]
  then
    echo "No java installation found."
    return 1
  elif [[ "$java_version_short" = "1." ]]
  then
    echo "Old java version $java_version found."
    return 1
  elif [[ "$java_version_short" -ge 11 ]]
  then
    echo "Java version $java_version found."
    return 0
  fi
}

function install_java {
  echo "Installing current JDK..."
  apt-get update
  apt-get install -y default-jre
}

function check_installation {
  installation_needed
  if [[ $? -eq 0 ]]
  then
    echo "The new java version >= 11 was successfully installed."
  else
    echo "The new Java version >= 11 could NOT be installed!"
  fi
}

function main {
  installation_needed
  if [[ $? -eq 1 ]]
  then
    install_java
    check_installation
  else
    echo "Java with version greater or equal 11 is already installed."
  fi
}

main

```




  
</details>
