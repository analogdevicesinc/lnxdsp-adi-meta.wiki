# Getting started

## keys generation

* Create directory to store the keys

```shell
sudo mkdir /opt/adi-testkeys
```

* Generate key Pair for LDR images signing using `adi_signtool`

**Note:** install [CCES (CrossCore Embedded Studio)](https://www.analog.com/en/design-center/evaluation-hardware-and-software/software/adswt-cces.html#software-relatedsoftware) package on your host machine.

```shell
cd /opt/adi-testkeys
/opt/analog/cces/2.11.1/adi_signtool genkeypair -algo ecdsa256 -outfile testkey.der
```

* Generate key and certificate for verified boot

```shell
openssl genrsa -F4 -out dev.key 2048
openssl req -batch -new -x509 -key dev.key -out dev.crt
```

## Build Linux image and SDK

* Fetch the sources

```shell
./bin/repo init \
   -u https://github.com/analogdevicesinc/lnxdsp-repo-manifest.git \
   -b develop/yocto-3.1.0 \
   -m develop-yocto-3.1.0.xml
./bin/repo sync -j$(nproc)
```

* Preparing the build work directory

```shell
source setup-environment --machine adsp-sc598-som-ezkit --distro adi-security --builddir adsp-build
```

* Add the following lines into `conf/local.conf`

```shell
ADI_SIGNTOOL_KEY="/opt/adi-testkeys/testkey.der"
ADI_SIGNTOOL_PATH="/opt/analog/cces/2.11.1/adi_signtool"

UBOOT_SIGN_KEYDIR = "/opt/adi-testkeys/"
UBOOT_SIGN_KEYNAME = "dev"
UBOOT_MKIMAGE_DTCOPTS = "-I dts -O dtb -p 2000"
```

* Building the Linux image

```shell
bitbake adsp-sc5xx-minimal 
```

* Building the SDK

```shell
bitbake adsp-sc5xx-minimal -c populate_sdk
```

* Install the SDK

```shell
cd tmp/deploy/sdk
sudo ./adi-security-glibc-x86_64-adsp-sc5xx-minimal-cortexa55-adsp-sc598-som-ezkit-toolchain-3.1.0.sh 
Analog Devices Inc Reference Distro (glibc) SDK installer version 3.1.0
=======================================================================
Enter target directory for SDK (default: /opt/adi-security/3.1.0): 
You are about to install the SDK to "/opt/adi-security/3.1.0". Proceed [Y/n]? Y
Extracting SDK......................................................................................................................done
Setting it up...done
SDK has been successfully set up and is ready to be used.
Each time you wish to use the SDK in a new shell session, you need to source the environment setup script e.g.
 $ . /opt/adi-security/3.1.0/environment-setup-cortexa55-adi_glibc-linux
```

## Setup the hardware


Before installing the software on to the development board, ensure that the following cables are connected:

<img src="https://github.com/analogdevicesinc/lnxdsp-adi-meta/assets/110021710/5471efe3-9cb0-44a1-a96e-72f453e1431f" width="400">

  * Board connected to network via ethernet cable using J13 connector.
  * Board connected to host PC using USB micro cable, connected to USB/UART port on the development board
  * Board connected to the ICE 1000 or ICE 2000 via the DEBUG port on the board
  * ICE is also connected to host PC via USB mini cable


On the carrier board is a set of micro switches labelled SW1.  These should all be set to the OFF position before continuing.

<img src="https://github.com/analogdevicesinc/lnxdsp-adi-meta/assets/110021710/5e285aff-e67d-4d9c-8157-7f596c32134b" width="400">


  * The Power jumper JP1 on the EV-SC598-SOM board should be fitted so that it shorts the two pins closest to the edge.  This will enable the routing of power from the SOMCRR-EZKIT.

  * The BOOT MODE selector on the EV-SC598-SOM board should be turned to "0".

<img src="https://github.com/analogdevicesinc/lnxdsp-adi-meta/assets/110021710/16242018-95c7-4494-a471-d088a5f52d33" width="400">


# Transfer, run and flash U-Boot on the board for the first time

| :memo:        | It's always good practice to erase the contents of ``/tftpboot/`` before running and/or flashing a new build of U-Boot or Linux. You can do so by executing ``rm /tftpboot/*`` on your host PC before proceeding|
|---------------|:------------------------|

## Transfer and run U-Boot on RAM

Copy the U-Boot binary & loader files to the tftp directory:

```Shell
cp tmp/deploy/images/adsp-sc598-som-ezkit/u-boot-proper-sc598-som-ezkit.elf /tftpboot/
cp tmp/deploy/images/adsp-sc598-som-ezkit/u-boot-spl-sc598-som-ezkit.elf /tftpboot/
cp tmp/deploy/images/adsp-sc598-som-ezkit/stage1-boot.ldr /tftpboot/
cp tmp/deploy/images/adsp-sc598-som-ezkit/stage1-boot-unsigned.ldr /tftpboot/ 
cp tmp/deploy/images/adsp-sc598-som-ezkit/stage2-boot.ldr /tftpboot/
cp tmp/deploy/images/adsp-sc598-som-ezkit/stage2-boot-unsigned.ldr /tftpboot/
```

The console output from U-Boot and later on Linux will appear on the USB serial port configured in minicom earlier so open up minicom.

``Terminal1: minicom``

```Shell
sudo minicom
```
  
In a separate console launch OpenOCD and connect to the development board.


``Terminal2: OpenOCD``

```Shell
sdk_usr=/opt/adi-security/3.1.0/sysroots/x86_64-adi_glibc_sdk-linux/usr/
$sdk_usr/bin/openocd -f $sdk_usr/share/openocd/scripts/interface/<ICE>.cfg -f $sdk_usr/share/openocd/scripts/target/adspsc59x_a55.cfg
```
Where ``<ICE>`` should be replaced with ``ice1000`` or ``ice2000`` depending on your hardware.
When successful you should see a message similar to the console output below

``Terminal2: OpenOCD``

```Shell
Open On-Chip Debugger (PKGVERSION)  OpenOCD 0.10.0-gf73da81ab (2023-10-12-17:05)
Licensed under GNU GPL v2
Report bugs to <processor.tools.support@analog.com>
Info : only one transport option; autoselect 'jtag'
adapter speed: 5000 kHz

Info : halt and restart using CTI enabled
Info : Listening on port 6666 for tcl connections
Info : Listening on port 4444 for telnet connections
Info : ICE-1000 firmware version is 1.0.2
Info : clock speed 5000 kHz
Info : JTAG tap: adspsc59x.adjc tap/device found: 0x0282e0cb (mfg: 0x065 (Analog Devices), part: 0x282e, ver: 0x0)
Info : JTAG tap: adspsc59x.cpu enabled
Info : DAP adspsc59x.cpu DPIDR indicates ADIv6 protocol is being used
Info : adspsc59x.cpu: hardware has 6 breakpoints, 4 watchpoints
Info : starting gdb server for adspsc59x.cpu on 3333
Info : Listening on port 3333 for gdb connections
```

In a third console window launch GDB and type ``target extended-remote :3333``. This will make GDB to connect to the gdbserver on the local host using port 3333. Then, load the U-Boot SPL into RAM by typing ``load``. Hit ``Ctrl+C`` to interrupt thereafter.

``Terminal3: GDB``

```Shell
cd /tftpboot
/opt/adi-security/3.1.0/sysroots/x86_64-adi_glibc_sdk-linux/usr/bin/aarch64-adi_glibc-linux/aarch64-adi_glibc-linux-gdb u-boot-spl-sc598-som-ezkit.elf
...
(gdb) target extended-remote :3333
Remote debugging using :3333
0x000000000000352c in ?? ()
(gdb) load
Loading section .text, size 0xe430 lma 0x20080000
Loading section .rodata, size 0x1d97 lma 0x2008e430
Loading section .dtb.init.rodata, size 0x1d60 lma 0x200901d0
Loading section .data, size 0xad1 lma 0x20091f30
Loading section __u_boot_list, size 0x1468 lma 0x20092a08
Start address 0x0000000020080000, load size 81504
Transfer rate: 30 KB/sec, 10188 bytes/write.
(gdb) c
Continuing.
^C
Program received signal SIGINT, Interrupt.
```

You will see a message on Terminal 1 running minicom, informing you that you can now load U-Boot Proper

``Terminal1: minicom``

```Shell
U-Boot SPL 2023.04 (Sep 21 2023 - 13:39:40 +0000)
ADI Boot Mode: 0x0 (JTAG/BOOTROM)
SPL execution has completed.  Please load U-Boot Proper via JTAG
```

Now, load U-Boot Proper into RAM.

``Terminal3: GDB``

```Shell
(gdb) load u-boot-proper-sc598-som-ezkit.elf 
Loading section .text, size 0x188 lma 0x96000000
Loading section .efi_runtime, size 0xb80 lma 0x96000188
Loading section .text_rest, size 0x6c348 lma 0x96001000
Loading section .rodata, size 0x15e51 lma 0x9606d348
Loading section .hash, size 0x18 lma 0x960831a0
Loading section .dtb.init.rodata, size 0x25b0 lma 0x960831c0
Loading section .data, size 0x4678 lma 0x96085770
Loading section .got, size 0x8 lma 0x96089de8
Loading section .got.plt, size 0x18 lma 0x96089df0
Loading section __u_boot_list, size 0x3b40 lma 0x96089e08
Loading section .efi_runtime_rel, size 0x1b0 lma 0x9608d948
Loading section .rela.dyn, size 0xd8f0 lma 0x9608daf8
Start address 0x0000000096000000, load size 635105
Transfer rate: 28 KB/sec, 13231 bytes/write.
(gdb) c
Continuing.
```

At this point U-Boot will now be running in RAM on your target board. You should see U-Boot booting in the minicom console (Terminal 1). Press a key to interrupt the boot process before the countdown terminates:

``Terminal1: minicom``

```Shell
U-Boot 2023.04 (Sep 21 2023 - 13:39:40 +0000)

CPU:   ADSP ADSP-SC598-0.0 (spi slave boot)
Model: ADI sc598-som-ezkit
DRAM:  224 MiB
Core:  142 devices, 22 uclasses, devicetree: embed
MMC:   mmc@310C7000: 0
Loading Environment from SPIFlash... SF: Detected is25lp512 with page size 256 Bytes, erase size 4 KiB, total 64 MiB
OK
In:    serial@0x31003000
Out:   serial@0x31003000
Err:   serial@0x31003000
Net:   eth0: eth0
Hit any key to stop autoboot:  0 
=> 
```


## Flash U-Boot to SPI Flash

In the U-Boot console, set the IP address of the Linux PC that hosts the U-Boot loader files (``stage1-boot.ldr``, ``stage1-boot-unsigned.ldr``, ``stage2-boot.ldr``, ``stage2-boot-unsigned.ldr``) on TFTP.

***Note:** We are going to use **stage1-boot-unsigned.ldr** and **stage2-boot-unsigned.ldr** to burn the secure boot key.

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

If your network **does NOT support** DHCP, run:
```Shell
=> set ipaddr <ADDR>
```

Where ``<ADDR>`` is the IP address you want to assign.

Next, run the U-Boot update command to copy the U-Boot loader files from the host PC to the target board, and write it into flash:
```Shell
=> sf probe 2:1
=> sf erase 0x0 0x01a0000
=> setenv stage1file stage1-boot-unsigned.ldr
=> setenv stage2file stage2-boot-unsigned.ldr 
=> run update_spi_uboot_only
```

You will see an output similar to the one below:
```Shell
=> run update_spi_uboot_only 
PHY 0x00: OUI = 0x80028, Model = 0x23, Rev = 0x01, 100baseT, FDX
Speed: 1000, full duplex
BOOTP broadcast 1
BOOTP broadcast 2
BOOTP broadcast 3
BOOTP broadcast 4
DHCP client bound to address 192.168.1.113 (2230 ms)
SF: Detected is25lp512 with page size 256 Bytes, erase size 4 KiB, total 64 MiB
SF: 1703936 bytes @ 0x0 Erased: OK
Speed: 1000, full duplex
Using eth0 device
TFTP from server 192.168.1.104; our IP address is 192.168.1.113
Filename 'stage1-boot-unsigned.ldr'.
Load address: 0x90000000
Loading: ######
         4.6 MiB/s
done
Bytes transferred = 81616 (13ed0 hex)
SF: Detected is25lp512 with page size 256 Bytes, erase size 4 KiB, total 64 MiB
device 0 offset 0x0, size 0x13ed0
SF: 81616 bytes @ 0x0 Written: OK
Speed: 1000, full duplex
Using eth0 device
TFTP from server 192.168.1.104; our IP address is 192.168.1.113
Filename 'stage2-boot-unsigned.ldr'.
Load address: 0x90000000
Loading: #################################################################
         ###########
         6.2 MiB/s
done
Bytes transferred = 1113856 (10ff00 hex)
SF: Detected is25lp512 with page size 256 Bytes, erase size 4 KiB, total 64 MiB
device 0 offset 0x40000, size 0x10ff00
SF: 1113856 bytes @ 0x40000 Written: OK
Saving Environment to SPIFlash... Erasing SPI flash...Writing to SPI flash...done
OK
=>
```

At this point the U-Boot binary is stored in flash. You can now disconnect the ICE-1000 or ICE-2000 from the development board and make sure to switch the BMODE to position 1. You will only need to reconnect this if your board fails to boot and you need to re-follow these instructions.


# Booting Linux

## Booting the minimal image from QSPI
The U-Boot console is used to copy U-Boot (SPL and Proper), the minimal root filesystem image and the fitImage (which contains the kernel image and dtb file) into RAM and then write them to Flash. Copy the required files from ``<BUILD DIR>/tmp/deploy/images`` to your ``/tftpboot`` directory.

```Shell
cp tmp/deploy/images/adsp-sc598-som-ezkit/stage1-boot.ldr /tftpboot/
cp tmp/deploy/images/adsp-sc598-som-ezkit/stage1-boot-unsigned.ldr /tftpboot/ 
cp tmp/deploy/images/adsp-sc598-som-ezkit/stage2-boot.ldr /tftpboot/
cp tmp/deploy/images/adsp-sc598-som-ezkit/stage2-boot-unsigned.ldr /tftpboot/
cp tmp/deploy/images/adsp-sc598-som-ezkit/fitImage /tftpboot/
cp tmp/deploy/images/adsp-sc598-som-ezkit/adsp-sc5xx-minimal-adsp-sc598-som-ezkit.jffs2 /tftpboot
```


If your network **supports** DHCP, run:
```Shell
=> run update_spi
```
<details closed>
  <summary>If your network does NOT support DHCP</summary>
in the U-Boot console configure the board IP address and remove "run init_ethernet;" from the "start_update_spi" command.

```Shell
=> setenv ipaddr <IPADDR>
=> edit start_update_spi
=> edit: <remove "run init_ethernet;" from here> sf probe ${sfdev}; sf erase 0 ${sfsize}; run update_spi_uboot; run update_spi_fit; run update_spi_rfs; sleep 3; saveenv
```

After editing ``start_update_spi``, proceed to running as ``update_spi``, as above.
</details>

You should see output similar to the following.
```Shell
=> run update_spi
PHY 0x00: OUI = 0x80028, Model = 0x23, Rev = 0x01, 100baseT, FDX
Speed: 1000, full duplex
BOOTP broadcast 1
BOOTP broadcast 2
BOOTP broadcast 3
BOOTP broadcast 4
DHCP client bound to address 192.168.1.113 (2201 ms)
SF: Detected is25lp512 with page size 256 Bytes, erase size 4 KiB, total 64 MiB
SF: 67108864 bytes @ 0x0 Erased: OK
Speed: 1000, full duplex
Using eth0 device
TFTP from server 192.168.1.104; our IP address is 192.168.1.113
Filename 'stage1-boot-unsigned.ldr'.
Load address: 0x90000000
Loading: ######
         4.9 MiB/s
done
Bytes transferred = 81616 (13ed0 hex)
SF: Detected is25lp512 with page size 256 Bytes, erase size 4 KiB, total 64 MiB
device 0 offset 0x0, size 0x13ed0
SF: 81616 bytes @ 0x0 Written: OK
Speed: 1000, full duplex
Using eth0 device
TFTP from server 192.168.1.104; our IP address is 192.168.1.113
Filename 'stage2-boot-unsigned.ldr'.
Load address: 0x90000000
Loading: #################################################################
         ###########
         6.4 MiB/s
done
Bytes transferred = 1113856 (10ff00 hex)
SF: Detected is25lp512 with page size 256 Bytes, erase size 4 KiB, total 64 MiB
device 0 offset 0x40000, size 0x10ff00
SF: 1113856 bytes @ 0x40000 Written: OK
Speed: 1000, full duplex
Using eth0 device
TFTP from server 192.168.1.104; our IP address is 192.168.1.113
Filename 'fitImage'.
Load address: 0x90000000
Loading: #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #############
         6.6 MiB/s
done
Bytes transferred = 8778378 (85f28a hex)
SF: Detected is25lp512 with page size 256 Bytes, erase size 4 KiB, total 64 MiB
device 0 offset 0x1a0000, size 0x85f28a
SF: 8778378 bytes @ 0x1a0000 Written: OK
Speed: 1000, full duplex
Using eth0 device
TFTP from server 192.168.1.104; our IP address is 192.168.1.113
Filename 'adsp-sc5xx-minimal-adsp-sc598-som-ezkit.jffs2'.
Load address: 0x90000000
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
         ############################################################
         6.6 MiB/s
done
Bytes transferred = 34275328 (20b0000 hex)
SF: Detected is25lp512 with page size 256 Bytes, erase size 4 KiB, total 64 MiB
device 0 offset 0x1020000, size 0x20b0000
SF: 34275328 bytes @ 0x1020000 Written: OK
Saving Environment to SPIFlash... Erasing SPI flash...Writing to SPI flash...done
OK
=> 
```

