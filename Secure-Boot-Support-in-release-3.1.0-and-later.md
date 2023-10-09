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

## Build Linux image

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

* Start building the Linux image

```shell
bitbake adsp-sc5xx-minimal 
```

