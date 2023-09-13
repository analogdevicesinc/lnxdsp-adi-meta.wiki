The build system is currently supported on host PCs running **Ubuntu 20.04 LTS 64-bit**.

# Installing Required Packages
In order to build and deploy Linux to your ADSP-SC598-EZKIT development board you will need to install the following packages on your host PC. 

```Shell
$ sudo apt-get update
$ sudo apt-get install -y gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat libsdl1.2-dev xterm u-boot-tools openssl curl tftpd-hpa python zstd liblz4-tool
```


# Configure TFTP Service
A TFTP server on the host is used to transfer images to the development board.
Install and configure.

```Shell
$ sudo vi /etc/default/tftpd-hpa

#Replace the existing file with the following
TFTP_USERNAME="tftp"
TFTP_DIRECTORY="/tftpboot"
TFTP_ADDRESS="0.0.0.0:69"
TFTP_OPTIONS="--secure"
#End of File
```

```Shell
$ sudo mkdir /tftpboot
$ sudo chmod 777 /tftpboot
$ sudo systemctl restart tftpd-hpa
```

# Configure Minicom
In order to communicate with the U-Boot bootloader, a UART connection must be made between the host PC and the development board. It is recommended that you use minicom to do this. Minicom must be configured to connect to U-Boot correctly.

On the host PC open a terminal and execute the following commands:

```Shell
$ sudo apt-get install -y minicom
$ sudo minicom -s

            +-----[configuration]------+
            | Filenames and paths      |
            | File transfer protocols  |
            | Serial port setup        |
            | Modem and dialing        |
            | Screen and keyboard      |
            | Save setup as dfl        |
            | Save setup as..          |
            | Exit                     |
            | Exit from Minicom        |
            +--------------------------+


# Select Serial port setup
     Set Serial Device to /dev/ttyUSB0
     Set Bps/Par/Bits to 115200 8N1
     Set Hardware Flow Control to No
     
     Close the Serial port setup option by press Esc
 Select Save setup as dfl
 Select Exit
```


| :point_up:    | `/dev/ttyUSB0` might not correspond to the serial port of the board on every system. You can determine which `/dev` entry your board uses by running `ls -l /dev/ttyUSB*` twice, once when the serial port of the board is plugged in, and once when it isn't. |
|---------------|:------------------------|

