1. download the Ubuntu image from here: https://ubuntu.com/download/raspberry-pi or https://cdimage.ubuntu.com/releases/
   - here will use Ubuntu 21.10 as the desktop version example: ubuntu-21.10-preinstalled-desktop-arm64+raspi.img.xz
   - and use the 20.04 as the server version example: https://cdimage.ubuntu.com/releases/20.04/release/ubuntu-20.04.4-preinstalled-server-arm64+raspi.img.xz
1. install rpi-imager as described here: https://www.raspberrypi.com/software/
   - `$ sudo apt install rpi-imager `
   - dd should work here as well
1. install the OS
   1. install the desktop version
      1. install the Ubuntu 21.10 images to the sdcard disk
         - For `Operating System`, select "Use custom", and then select the file downloaded
         - click the write button, and update the sdcard disk
         - In the settings, you could enable more feature, like enabling ssh, setting user name password, wifi, timezon, keyboard, etc
      1. boot the RaspberryPi4 board with the updated sdcard
         - select language, keyboard, timezone, username/passwd
   1. install the server version
      - ssh login with the ubuntu/ubuntu account/passwd information, after the boot finished
1. install package for the ubuntu system to work
   - change password for the root account, so that we could recovery when there is any broken problem: sudo su -
   - give the current user the sudo NOPASSWD permission
   - sudo apt-get update && sudo apt-get upgrade
   - sudo apt-get install openssh-server nfs-common nfs-kernel-server vim
1. Adjusting APT Sources for Multiarch
   - https://android.googlesource.com/device/google/cuttlefish/+/HEAD/multiarch-howto.md
   - update /etc/apt/sources.list
        ```
        #!/bin/bash
        cp /etc/apt/sources.list /etc/apt/sources.list.bak
        (
          (grep ^deb /etc/apt/sources.list | sed 's/deb /deb [arch=arm64] /') && \
          (grep ^deb /etc/apt/sources.list | sed 's/deb /deb [arch=amd64] /g; s/ports\.ubuntu/archive.ubuntu/g; s/ubuntu-ports/ubuntu/g') \
        ) | tee /tmp/sources.list
        mv /tmp/sources.list /etc/apt/sources.list
        ```
   - sudo dpkg --add-architecture amd64
   - sudo apt update
   - sudo apt install qemu-user-static
        ```
          14:11:52 rpi4:.local$ adb devices
          -bash: /usr/bin/adb: cannot execute binary file: Exec format error
          14:11:56 rpi4:.local$ 
        ```
    - sudo apt install libc6:amd64
        ```
           14:33:02 rpi4:cuttlefish$ adb devices
           x86_64-binfmt-P: Could not open '/lib64/ld-linux-x86-64.so.2': No such file or directory
           14:33:06 rpi4:cuttlefish$
        ```
1. install jdk, aapt, adb tools for cts/vts packages
    - sudo apt-get install openjdk-11-jdk aapt
        ```
        14:45:49 rpi4:cts-vts$ ./android-cts/tools/cts-tradefed 
        Unable to find java in path.
        14:45:54 rpi4:cts-vts$
        ```
    - install SDK platform-tools: https://developer.android.com/studio/releases/platform-tools
      - https://dl.google.com/android/repository/platform-tools_r33.0.1-linux.zip
    - cts/vts packages: 
      - https://source.android.com/compatibility/cts/downloads
      - https://ci.android.com/builds/branches/aosp-master/grid  test_suites_arm64 variant
    - sudo apt install android-sdk-platform-tools-common for udev rules in /lib/udev/rules.d/51-android.rules 
1. running cts/vts packages:
    ```
    14:55:51 rpi4:cts-vts$ ./android-cts/tools/cts-tradefed 
    qemu: uncaught target signal 11 (Segmentation fault) - core dumped
    ./android-cts/tools/cts-tradefed: line 119: 54212 Segmentation fault      (core dumped) ${JAVA_BINARY} $RDBG_FLAG -Xmx6g -XX:+HeapDumpOnOutOfMemoryError -cp ${JAR_PATH} -DCTS_ROOT=${CTS_ROOT} com.android.compatibility.common.tradefed.command.CompatibilityConsole "$@"
    14:59:32 rpi4:cts-vts$ 
    ```