| :warning: WARNING          |
|:---------------------------|
| This version is currently under development      |

# Setting Up Your Host PC
The build system is currently supported on host PCs running Ubuntu 20.04 LTS 64-bit. For setting up your host PC, please see the [Setting Up Your Host PC](https://github.com/analogdevicesinc/lnxdsp-adi-meta/wiki/Setting-Up-Your-Host-PC) page.

# Fetching the Sources
The source is fully contained in the [Analog Devices Linux for ADSP repositories](https://github.com/analogdevicesinc?q=lnxdsp&type=all&language=&sort=).

To install the sources: 

```Shell
mkdir ~/gxp
cd ~/gxp
mkdir bin
curl http://commondatastorage.googleapis.com/git-repo-downloads/repo > ./bin/repo
chmod a+x ./bin/repo
./bin/repo init \
   -u https://github.com/analogdevicesinc/lnxdsp-repo-manifest.git \
   -b develop/yocto-3.1.0 \
   -m develop-yocto-3.1.0.xml
./bin/repo sync
```

# Building the Image
## Preparing the buildtool
Yocto requires the environment to be configured before building is possible.  A setup-environment script in the gxp folder contains all the required environment settings for your build target.
Source the setup script for your board:
```Shell
source setup-environment -m adsp-sc594-som-ezkit
```

Sourcing the script will configure your build environment and create a build folder along with a local build configuration file.  See the Yocto Manual for further details.

| :memo:        | Note that the build environment needs to be sourced once only before building.  If later working in a different terminal, the `setup-environment` script should be sourced again.  If sourcing the `setup-environment` script is done without specifying the machine, Yocto will reuse the previous configuration settings and retain any changes made to the files in the `conf` folder       |
|---------------|:------------------------|


## Building the example
You can build two different versions of the root file system; minimal and full.
To build the example images invoke bitbake from within the build directory created previously.

```Shell
bitbake adsp-sc5xx-minimal
bitbake adsp-sc5xx-full
```

When the build completes you will see a warning that the ELF binary has relocations in .text. It is OK to ignore this warning

| :memo:        | Building a Linux distribution with Yocto is a significantly demanding process, both in CPU and network usage. A full build from scratch is estimated to take around 170 minutes for an 11th Gen Intel Core i5-11500T with 16 GB of RAM and a stable, fast Internet connection. This estimate can go up significantly for a poorer Internet connection or CPU resources, so set aside plenty of time for a clean build. |
|---------------|:------------------------|

## Building the SDK
The SDK will provide you with the cross toolchain needed to develop application for the target board, alongside various miscellaneous tools. Notably, it will provide you with OpenOCD and GDB, which you can use to run and flash U-Boot on the board.

The SDK can be built for the ``adsp-sc5xx-minimal`` image or the ``adsp-sc5xx-full`` image. To build the SDK for the ``adsp-sc5xx-minimal`` image invoke bitbake from within the build directory created previously.

```Shell
bitbake adsp-sc5xx-minimal -c populate_sdk
```
or for the adsp-sc5xx-full image
```Shell
bitbake adsp-sc5xx-full -c populate_sdk
```

When the build has completed you will find a set of files in the ``<BUILD_DIR>/tmp/deploy/sdk`` directory. For example, the minimal image on SC594:
```Shell
ls tmp/deploy/sdk
adi-distro-glibc-glibc-x86_64-adsp-sc5xx-minimal-cortexa5t2hf-neon-adsp-sc594-som-ezkit-toolchain-3.1.0.host.manifest
adi-distro-glibc-glibc-x86_64-adsp-sc5xx-minimal-cortexa5t2hf-neon-adsp-sc594-som-ezkit-toolchain-3.1.0.sh
adi-distro-glibc-glibc-x86_64-adsp-sc5xx-minimal-cortexa5t2hf-neon-adsp-sc594-som-ezkit-toolchain-3.1.0.target.manifest
adi-distro-glibc-glibc-x86_64-adsp-sc5xx-minimal-cortexa5t2hf-neon-adsp-sc594-som-ezkit-toolchain-3.1.0.testdata.json
```

The ``adi-distro-glibc-glibc-x86_64-adsp-sc5xx-minimal-cortexa5t2hf-neon-adsp-sc594-som-ezkit-toolchain-3.1.0.sh`` is a self-extracting archive containing the SDK.

## Installing the SDK
Invoke the self-extracting archive.
It will default to installing to ``/opt/adi-distro-glibc/3.1.0`` but gives you the option to select your own install folder during the installation.
For the minimal image on SC594
```Shell
./adi-distro-glibc-glibc-x86_64-adsp-sc5xx-minimal-cortexa55-adsp-sc594-som-ezkit-toolchain-3.1.0.sh
Analog Devices Inc Reference Distro (glibc) SDK installer version 3.1.0
=======================================================================
Enter target directory for SDK (default: /opt/adi-distro-glibc/3.1.0):
You are about to install the SDK to "/opt/adi-distro-glibc/3.1.0". Proceed [Y/n]?
Extracting SDK....................................................................................................................done
Setting it up...done
SDK has been successfully set up and is ready to be used.
Each time you wish to use the SDK in a new shell session, you need to source the environment setup script e.g.
 $ . /opt/adi-distro-glibc/3.1.0/environment-setup-cortexa55-adi_glibc-linux
```

Your SDK is now installed.

# Setup the hardware


Before installing the software on to the development board, ensure that the following cables are connected:

<img src="https://github.com/analogdevicesinc/lnxdsp-adi-meta/assets/110021710/5471efe3-9cb0-44a1-a96e-72f453e1431f" width="400">

  * Board connected to network via ethernet cable using J13 connector.
  * Board connected to host PC using USB micro cable, connected to USB/UART port on the development board
  * Board connected to the ICE 1000 or ICE 2000 via the DEBUG port on the board
  * ICE is also connected to host PC via USB mini cable


On the carrier board is a set of micro switches labelled SW1.  These should all be set to the OFF position before continuing.

<img src="https://github.com/analogdevicesinc/lnxdsp-adi-meta/assets/110021710/40447d52-8dce-4a0d-8cd8-5c0ec4d00537" width="400">

  * The Power jumper JP1 on the EV-SC594-SOM board should be fitted so that it shorts the two pins closest to the edge.  This will enable the routing of power from the SOMCRR-EZKIT.

  * The BOOT MODE selector on the EV-SC594-SOM board should be turned to "0".

<img src="https://github.com/analogdevicesinc/lnxdsp-adi-meta/assets/110021710/b48d9b27-1c1a-4452-8936-e462d2f79cca" width="400">


# Transfer, run and flash U-Boot on the board for the first time

| :memo:        | It's always good practice to erase the contents of ``/tftpboot/`` before running and/or flashing a new build of U-Boot or Linux. You can do so by executing ``rm /tftpboot/*`` on your host PC before proceeding|
|---------------|:------------------------|

## Transfer and run U-Boot on RAM

Copy the U-Boot binary & loader files to the tftp directory:

```Shell
cp tmp/deploy/images/adsp-sc594-som-ezkit/u-boot-proper-sc594-som-ezkit.elf /tftpboot/
cp tmp/deploy/images/adsp-sc594-som-ezkit/u-boot-spl-sc594-som-ezkit.elf /tftpboot/
cp tmp/deploy/images/adsp-sc594-som-ezkit/stage1-boot.ldr /tftpboot/
cp tmp/deploy/images/adsp-sc594-som-ezkit/stage2-boot.ldr /tftpboot/
```

The console output from U-Boot and later on Linux will appear on the USB serial port configured in minicom earlier so open up minicom.

``Terminal1: minicom``

```Shell
sudo minicom
```
  
In a separate console launch OpenOCD and connect to the development board.


``Terminal2: OpenOCD``

```Shell
sdk_usr=/opt/adi-distro-glibc/3.1.0/sysroots/x86_64-adi_glibc_sdk-linux/usr/
$sdk_usr/bin/openocd -f $sdk_usr/share/openocd/scripts/interface/<ICE>.cfg -f $sdk_usr/share/openocd/scripts/target/adspsc59x.cfg
```

Where ``<ICE>`` should be replaced with ``ice1000`` or ``ice2000`` depending on your hardware.
When successful you should see a message similar to the console output below

``Terminal2: OpenOCD``

```Shell
Open On-Chip Debugger (PKGVERSION)  OpenOCD 0.10.0-g40378454d (2023-04-05-10:35)
Licensed under GNU GPL v2
Report bugs to <processor.tools.support@analog.com>
adapter speed: 1000 kHz
Info : transports supported by the debug adapter: "jtag", "swd"
Info : auto-select transport "jtag"
halt and restart using CTI
trst_only separate trst_push_pull
Info : ICE-1000 firmware version is 1.0.2
Info : clock speed 1000 kHz
Info : JTAG tap: adspsc59x.adjc tap/device found: 0x028240cb (mfg: 0x065, part: 0x2824, ver: 0x0)
Info : JTAG tap: adspsc59x.dap enabled
Info : adspsc59x.dap: hardware has 3 breakpoints, 2 watchpoints
Info : adspsc59x.dap: but you can only set 1 watchpoint
```

In a third console window launch GDB and type ``target extended-remote :3333``. This will make GDB to connect to the gdbserver on the local host using port 3333. Then, load the U-Boot SPL into RAM by typing ``load``. Hit ``Ctrl+C`` to interrupt thereafter.

``Terminal3: GDB``

```Shell
cd /tftpboot
/opt/adi-distro-glibc/3.1.0/sysroots/x86_64-adi_glibc_sdk-linux/usr/bin/arm-adi_glibc-linux-gnueabi/arm-adi_glibc-linux-gnueabi-gdb u-boot-spl-sc594-som-ezkit.elf
...
(gdb) target extended-remote :3333
Remote debugging using :3333
0x00005f96 in ?? ()
(gdb) load
Loading section .text, size 0xef3c lma 0x20080000
Loading section .rodata, size 0x204f lma 0x2008ef3c
Loading section .dtb.init.rodata, size 0x1740 lma 0x20090f90
Loading section .data, size 0x548 lma 0x200926d0
Loading section .u_boot_list, size 0xc38 lma 0x20092c18
Start address 0x20080000, load size 79947
Transfer rate: 31 KB/sec, 9993 bytes/write.
(gdb) c
Continuing.
^C
Program received signal SIGINT, Interrupt.
```

You will see a message on Terminal 1 running minicom, informing you that you can now load U-Boot Proper

``Terminal1: minicom``

```Shell
U-Boot SPL 2020.10 (Mar 16 2023 - 13:07:24 +0000)
ADI Boot Mode: 0x0 (JTAG/BOOTROM)
SPL execution has completed.  Please load U-Boot Proper via JTAG
```

Now, load U-Boot Proper into RAM.

``Terminal3: GDB``

```Shell
(gdb) load u-boot-proper-sc594-som-ezkit.elf
Loading section .text, size 0x3a8 lma 0xb2200000
Loading section .efi_runtime, size 0xdf0 lma 0xb22003a8
Loading section .text_rest, size 0x510f4 lma 0xb22011a0
Loading section .rodata, size 0x10536 lma 0xb2252298
Loading section .hash, size 0x18 lma 0xb22627d0
Loading section .dtb.init.rodata, size 0x1e50 lma 0xb22627f0
Loading section .data, size 0x2fd8 lma 0xb2264640
Loading section .got.plt, size 0xc lma 0xb2267618
Loading section .u_boot_list, size 0x1908 lma 0xb2267624
Loading section .efi_runtime_rel, size 0xd0 lma 0xb2268f2c
Loading section .rel.dyn, size 0xaee8 lma 0xb2268ffc
Loading section .dynsym, size 0x30 lma 0xb2273ee4
Loading section .dynstr, size 0x1 lma 0xb2273f14
Loading section .dynamic, size 0x90 lma 0xb2273f18
Loading section .gnu.hash, size 0x18 lma 0xb2273fa8
Start address 0xb2200000, load size 475047
Transfer rate: 31 KB/sec, 11586 bytes/write.
(gdb) c
Continuing.
```

At this point U-Boot will now be running in RAM on your target board. You should see U-Boot booting in the minicom console (Terminal 1). Press a key to interrupt the boot process before the countdown terminates:

``Terminal1: minicom``

```Shell
U-Boot 2020.10 (Mar 16 2023 - 13:07:24 +0000)
 
CPU:   ADSP ADSP-SC594-0.0 (spi slave boot)
Detected Revision: 1.1
Model: ADI sc594-som-ezkit
DRAM:  992 MiB
WDT:   Not found!
MMC:
Loading Environment from SPIFlash... Read ID via 1x SPI: 9d 5a 19
SF: Detected is25lx256 with page size 256 Bytes, erase size 128 KiB, total 32 MiB
OK
In:    serial@0x31003000
Out:   serial@0x31003000
Err:   serial@0x31003000
Net:   eth0: eth0
Error: eth1 address not set.
 
Hit any key to stop autoboot:  0
=>
```


## Flash U-Boot to SPI Flash

In the U-Boot console, set the IP address of the Linux PC that hosts the U-Boot loader files (``stage1-boot.ldr`` & ``stage2-boot.ldr``) on TFTP.

``Terminal1: minicom``

```Shell
=> setenv tftpserverip <SERVERIP>
``` 

| :memo:        | To find the IP address of your host Linux PC you can issue the ``ip addr`` command from the shell or console. |
|---------------|:------------------------|

If your network **supports** DHCP, run:
```Shell
=> dhcp
```

If your network **does NOT support** DHCP, in the U-Boot console configure the board IP address you want the board to be assigned with (`<IPADDR>`) and remove "`dhcp;`" from the "`init_ethernet`" command: 

```Shell
=> setenv ipaddr <IPADDR>
=> edit init_ethernet
=> edit: mii info; <remove "dhcp;" from here>; setenv serverip ${tftpserverip};
=> saveenv
```

i.e. `init_ethernet` should now be `init_ethernet=mii info; setenv serverip ${tftpserverip};`, where prior to this change it was `init_ethernet=mii info; dhcp; setenv serverip ${tftpserverip};`

| :memo:        | If flashing a board that had been previously programmed, it's good to erase the whole flash before as sometimes previous U-Boot installations might leave remnants. You can do that by typing ``=> run erase_spi`` on the U-Boot prompt before proceeding to the following instructions |
|---------------|:------------------------|

Next, run the U-Boot update command to copy the U-Boot loader files from the host PC to the target board, and write it into flash:
```Shell
=> run update_spi_uboot_only
```

You will see an output similar to the one below:
```Shell
=> run update_spi_uboot_only
Speed: 1000, full duplex
Using eth0 device
TFTP from server 10.37.33.116; our IP address is 10.37.33.113
Filename 'stage1-boot.ldr'.
Load address: 0x96000000
Loading: ########
         4.8 MiB/s
done
Bytes transferred = 115008 (1c140 hex)
SF: Detected is25lp512 with page size 256 Bytes, erase size 64 KiB, total 64 MiB
device 0 offset 0x0, size 0x1c140
SF: 115008 bytes @ 0x0 Written: OK
Speed: 1000, full duplex
Using eth0 device
TFTP from server 10.37.33.116; our IP address is 10.37.33.113
Filename 'stage2-boot.ldr'.
Load address: 0x96000000
Loading: ###########################################
         5.3 MiB/s
done
Bytes transferred = 629616 (99b70 hex)
SF: Detected is25lp512 with page size 256 Bytes, erase size 64 KiB, total 64 MiB
device 0 offset 0x20000, size 0x99b70
SF: 629616 bytes @ 0x20000 Written: OK
```

In order to store the ``tftpserverip`` and the DHCP or otherwise assigned IP address of the board and have them available on next boot, you can run the following command:
```Shell
=> saveenv
Saving Environment to SPIFlash... Erasing SPI flash...Writing to SPI flash...done
OK
```
At this point the U-Boot binary is stored in flash. You can now disconnect the ICE-1000 or ICE-2000 from the development board and make sure to switch the BMODE to position 1. You will only need to reconnect this if your board fails to boot and you need to re-follow these instructions.


# Booting Linux

## Booting the minimal image from QSPI
The U-Boot console is used to copy U-Boot (SPL and Proper), the minimal root filesystem image and the fitImage (which contains the kernel image and dtb file) into RAM and then write them to Flash. Copy the required files from ``<BUILD DIR>/tmp/deploy/images`` to your ``/tftpboot`` directory.

```Shell
cp tmp/deploy/images/adsp-sc594-som-ezkit/stage1-boot.ldr /tftpboot/
cp tmp/deploy/images/adsp-sc594-som-ezkit/stage2-boot.ldr /tftpboot/
cp tmp/deploy/images/adsp-sc594-som-ezkit/fitImage /tftpboot/
cp tmp/deploy/images/adsp-sc594-som-ezkit/adsp-sc5xx-minimal-adsp-sc594-som-ezkit.jffs2 /tftpboot
```


If your network **supports** DHCP, run:
```Shell
=> run update_spi
```
<details closed>
  <summary>If your network does NOT support DHCP</summary>
in the U-Boot console configure the board IP address you want the board to be assigned with (`<IPADDR>`) and remove "`dhcp;`" from the "`init_ethernet`" command.

```Shell
=> setenv ipaddr <IPADDR>
=> edit init_ethernet
=> edit: mii info; <remove "dhcp;" from here>; setenv serverip ${tftpserverip};
=> saveenv
```

i.e. `init_ethernet` should now be `init_ethernet=mii info; setenv serverip ${tftpserverip};`, where prior to this change it was `init_ethernet=mii info; dhcp; setenv serverip ${tftpserverip};`

After editing ``start_update_spi``, proceed to running as ``update_spi``, as above.
</details>

You should see output similar to the following.
```Shell
=> run update_spi
PHY 0x00: OUI = 0x80028, Model = 0x23, Rev = 0x01, 100baseT, FDX
Speed: 1000, full duplex
BOOTP broadcast 1
DHCP client bound to address 10.37.33.113 (90 ms)
SF: Detected is25lp512 with page size 256 Bytes, erase size 64 KiB, total 64 MiB
SF: 67108864 bytes @ 0x0 Erased: OK
Speed: 1000, full duplex
Using eth0 device
TFTP from server 10.37.33.116; our IP address is 10.37.33.113
Filename 'stage1-boot.ldr'.
Load address: 0x82000000
Loading: ######
         2.9 MiB/s
done
Bytes transferred = 80032 (138a0 hex)
SF: Detected is25lp512 with page size 256 Bytes, erase size 64 KiB, total 64 MiB
device 0 offset 0x0, size 0x138a0
SF: 80032 bytes @ 0x0 Written: OK
Speed: 1000, full duplex
Using eth0 device
TFTP from server 10.37.33.116; our IP address is 10.37.33.113
Filename 'stage2-boot.ldr'.
Load address: 0x82000000
Loading: #################################
         4.7 MiB/s
done
Bytes transferred = 475344 (740d0 hex)
SF: Detected is25lp512 with page size 256 Bytes, erase size 64 KiB, total 64 MiB
device 0 offset 0x20000, size 0x740d0
SF: 475344 bytes @ 0x20000 Written: OK
Speed: 1000, full duplex
Using eth0 device
TFTP from server 10.37.33.116; our IP address is 10.37.33.113
Filename 'fitImage'.
Load address: 0x82000000
Loading: #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
 
         5 MiB/s
done
Bytes transferred = 6678526 (65e7fe hex)
SF: Detected is25lp512 with page size 256 Bytes, erase size 64 KiB, total 64 MiB
device 0 offset 0x100000, size 0x65e7fe
SF: 6678526 bytes @ 0x100000 Written: OK
Speed: 1000, full duplex
Using eth0 device
TFTP from server 10.37.33.116; our IP address is 10.37.33.113
Filename 'adsp-sc5xx-minimal-adsp-sc594-som-ezkit.jffs2'.
Load address: 0x82000000
Loading: #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #####################################################
         5 MiB/s
done
Bytes transferred = 21757952 (14c0000 hex)
SF: Detected is25lp512 with page size 256 Bytes, erase size 64 KiB, total 64 MiB
device 0 offset 0x900000, size 0x14c0000
SF: 21757952 bytes @ 0x900000 Written: OK
Saving Environment to SPIFlash... SF: Detected is25lx256 with page size 256 Bytes, erase size 128 KiB, total 32 MiB
Erasing SPI flash...Writing to SPI flash...done
OK
=>
```

The U-Boot image, root filesystem and Linux kernel are now stored in QSPI. Adjust the BOOT MODE selector to **position 1** and press the RESET button, the board should boot into Linux.



```Shell
...
         Starting Record Runlevel Change in UTMP...
[  OK  ] Finished Record Runlevel Change in UTMP.


     @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
     @@@@@@@@  @@@@@@@@@@@@@@@@@@@@@@@@@@@@@     
     @@@@@@@@     @@@@@@@@@@@@@@@@@@@@@@@@@@
     @@@@@@@@        @@@@@@@@@@@@@@@@@@@@@@@
     @@@@@@@@            @@@@@@@@@@@@@@@@@@@
     @@@@@@@@               @@@@@@@@@@@@@@@@
     @@@@@@@@                   @@@@@@@@@@@@
     @@@@@@@@                     @@@@@@@@@@
     @@@@@@@@                        @@@@@@@
     @@@@@@@@                     @@@@@@@@@@
     @@@@@@@@                   @@@@@@@@@@@@
     @@@@@@@@               @@@@@@@@@@@@@@@@
     @@@@@@@@            @@@@@@@@@@@@@@@@@@@
     @@@@@@@@        @@@@@@@@@@@@@@@@@@@@@@@
     @@@@@@@@     @@@@@@@@@@@@@@@@@@@@@@@@@@
     @@@@@@@@  @@@@@@@@@@@@@@@@@@@@@@@@@@@@@
     @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@

        Analog Devices Yocto Distribution
                 www.analog.com
              www.yoctoproject.org
     
     ***************************************
     ************* PLEASE NOTE *************
     ***************************************
     * This is an evaluation system with   *
     * default username/password           *
     ***************************************
     ******* NOT FIT FOR PRODUCTION ********
     ***************************************

adsp-sc594-som-ezkit login: root 
Password: 
root@adsp-sc594-som-ezkit:~#
```

The username is **root** and the password is **adi**.

## Booting the minimal image from OSPI
Repeat the steps to boot from QSPI, but do:

```Shell
=> run update_ospi
```

## Network Booting

In order to boot Linux via the network, the TFTP server should be setup as indicated in the [Setting Up Your Host PC](https://github.com/analogdevicesinc/lnxdsp-adi-meta/wiki/Setting-Up-Your-Host-PC) page, and a copy of the fitImage should be copied into the ``/tftpboot`` directory.

```Shell
cp tmp/deploy/images/adsp-sc594-som-ezkit/fitImage /tftpboot/
```

### NFS Boot

In order to boot Linux via NFS, the NFS server should be setup as indicated in [Setting Up Your Host PC: Configure NFS Server](https://github.com/analogdevicesinc/lnxdsp-adi-meta/wiki/Setting-Up-Your-Host-PC#configure-nfs-server).

The root filesystem should then be copied to ``/romfs``.

```Shell
sudo tar -xf tmp/deploy/images/adsp-sc594-som-ezkit/adsp-sc5xx-full-adsp-sc594-som-ezkit.tar.xz -C /romfs
```

Next, on the target, from u-boot, run the following command:
```Shell
=> run nfsboot
......
......
         Starting Record Runlevel Change in UTMP...
[  OK  ] Finished Record Runlevel Change in UTMP.


     @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
     @@@@@@@@  @@@@@@@@@@@@@@@@@@@@@@@@@@@@@     
     @@@@@@@@     @@@@@@@@@@@@@@@@@@@@@@@@@@
     @@@@@@@@        @@@@@@@@@@@@@@@@@@@@@@@
     @@@@@@@@            @@@@@@@@@@@@@@@@@@@
     @@@@@@@@               @@@@@@@@@@@@@@@@
     @@@@@@@@                   @@@@@@@@@@@@
     @@@@@@@@                     @@@@@@@@@@
     @@@@@@@@                        @@@@@@@
     @@@@@@@@                     @@@@@@@@@@
     @@@@@@@@                   @@@@@@@@@@@@
     @@@@@@@@               @@@@@@@@@@@@@@@@
     @@@@@@@@            @@@@@@@@@@@@@@@@@@@
     @@@@@@@@        @@@@@@@@@@@@@@@@@@@@@@@
     @@@@@@@@     @@@@@@@@@@@@@@@@@@@@@@@@@@
     @@@@@@@@  @@@@@@@@@@@@@@@@@@@@@@@@@@@@@
     @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@

        Analog Devices Yocto Distribution
                 www.analog.com
              www.yoctoproject.org
     
     ***************************************
     ************* PLEASE NOTE *************
     ***************************************
     * This is an evaluation system with   *
     * default username/password           *
     ***************************************
     ******* NOT FIT FOR PRODUCTION ********
     ***************************************

adsp-sc594-som-ezkit login: root
Password: 
root@adsp-sc594-som-ezkit:~#
```

## Booting Linux from USB Mass Storage

### Formatting USB stick
First step is to format USB stick to U-Boot supported formats. 

To format the USB stick, follow the commands below. The example code in this section assumes that the USB device is reported to be ``/dev/sda``. Ensure that you change these commands to use your device. 

```Shell
sudo parted /dev/sda 
GNU Parted 3.3
Using /dev/sda
Welcome to GNU Parted! Type 'help' to view a list of commands.
(parted) mklabel msdos                                                    
Warning: The existing disk label on /dev/sda will be destroyed and all data on this disk will be lost. Do you want to continue?
Yes/No? Yes                                                               
(parted) mkpart primary ext4 0 16000MB                                    
Warning: The resulting partition is not properly aligned for best performance: 1s % 2048s != 0s
Ignore/Cancel? Ignore                                                     
(parted) print                                                            
Model: Kingston DataTraveler 3.0 (scsi)
Disk /dev/sda: 30.9GB
Sector size (logical/physical): 512B/512B
Partition Table: msdos
Disk Flags: 

Number  Start  End     Size    Type     File system  Flags
 1      512B   16.0GB  16.0GB  primary  ext4         lba

(parted) q                                                                
Information: You may need to update /etc/fstab.
```

Format the USB stick to EXT4 filesystem
```Shell
sudo mkfs.ext4 -F /dev/sda1
```
### Writing fitImage and rootfs image to USB Mass Storage

```Shell
mkdir /tmp/usb
sudo mount -t ext4 /dev/sda1 /tmp/usb
sudo mkdir /tmp/usb/boot
sudo cp -v ./tmp/deploy/images/adsp-sc598-som-ezkit/fitImage /tmp/usb/boot
sudo tar -C /tmp/usb/ -xf ./tmp/deploy/images/adsp-sc598-som-ezkit/adsp-sc5xx-minimal-adsp-sc598-som-ezkit.tar.xz 
sync
sudo umount /tmp/usb
```


### Booting Linux from the USB Mass Storage device

To boot from ADSP-SC594-EZKIT run in u-boot

```Shell
=> setenv usbargs 'setenv bootargs root=/dev/sda1 rw rootfstype=ext4 rootwait earlycon=adi_uart,0x31003000 console=ttySC0,115200 vmalloc=512M'
=> setenv usbload 'ext4load usb 0:1 ${loadaddr} /boot/${imagefile};'
=> setenv usbboot 'usb start; run usbload; run usbargs; bootm ${loadaddr};'
```
Added 'edit bootcmd' bubble
And type to boot
```Shell
=> run usbboot
```

Now the rootfs is set to your USB stick and amount of space equals of size of partition on USB stick. 

| :memo:        | You can manually change the default boot method U-Boot is going to use upon the next restart and on. To do this, type `=> edit bootcmd`, erase the current boot method and type in your preferred one. E.g. `edit: run spiboot`, erase `spiboot` and type `usbboot` or another boot method command of preference, and hit 'Enter'. Save the change by typing `saveenv` and hit 'Enter'. U-Boot will now boot using USB Mass Storage if left uninterrupted when loaded upon subsequent boots |
|---------------|:------------------------|