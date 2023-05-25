Testing this Asterisk audio-codec module was a bit of a challenge because many projects removed BroadVoice32 (BV32) already, use the non-HD variant BroadVoice16 (BV16), or do not come with BV32 enabled on default, and lack a guide on how to enable BV32. The steps below install the BroadVoice32 library in version 1.2 as expected by some projects like Baresip, a VoIP/SIP phone started from the Terminal. First, download the file [BroadVoice32OpenSource.v1.2.zip](https://docs.broadcom.com/docs/12358448). The shared library has to be named `libbv32.so`. Furthermore, the header files of that library are required to include their needed headers already. For this, download two patches: [bv32_makefile.patch](https://github.com/traud/asterisk-broadvoice/files/11546035/bv32_makefile.patch) and [bv32_library.patch](https://github.com/traud/asterisk-broadvoice/files/11546034/bv32_library.patch). After downloading those three files, follow these steps in the Terminal:
```
cd ~/Downloads/
sudo apt install build-essential
unzip -qq ./BroadVoice32OpenSource.v1.2.zip
cd ./BroadVoice32/FloatingPoint/
patch -p0 <~/Downloads/bv32_library.patch
sudo mkdir /usr/local/include/bvcommon
sudo cp -R ./bvcommon/*.h /usr/local/include/bvcommon/
sudo mkdir /usr/local/include/bv32
sudo cp -R ./bv32/*.h /usr/local/include/bv32/
cd ./Linux/
patch -p0 <~/Downloads/bv32_makefile.patch
make
sudo cp ./libbv32.so /usr/local/lib/
sudo ldconfig
```
Baresip [removed](https://github.com/baresip/baresip/commit/5c3051ca7df1e3c9334bd0776d314fa47d1247c3) BV32 with release 0.6.5. You could reverse that change, use its [parent commit](https://github.com/baresip/baresip/blob/f4c9ce6da13df1812b334390c3aaefb5da4820a9/modules/bv32/bv32.c), or go for the source code of [release 0.6.4](https://github.com/baresip/baresip/releases/tag/v0.6.4). Instead, the following steps assume Ubuntu 20.04 LTS (focal) and its [provided](https://packages.ubuntu.com/source/focal/baresip) Baresip, which is based on release 0.6.1.
With that, the shared library and the header files are as expected. Now, we re-build Baresip but install not everything but its module for BV32. Therefore, you have to install Baresip as usual before. Besides that, we fix the module for the audio codec AMR-WB:
```
cd ~/Downloads/
sudo apt install libopencore-amrnb-dev libopencore-amrwb-dev libvo-amrwbenc-dev
sudo apt install build-essential libre-dev librem-dev libssl-dev baresip
wget archive.ubuntu.com/ubuntu/pool/universe/b/baresip/baresip_0.6.1-1build4.debian.tar.xz
tar -xf ./baresip_0.6.1-1build4.debian.tar.xz
wget archive.ubuntu.com/ubuntu/pool/universe/b/baresip/baresip_0.6.1.orig.tar.gz
tar -xf ./baresip_0.6.1.orig.tar.gz
cd ./baresip-0.6.1/
wget github.com/baresip/baresip/commit/36cc2b609f1f8aa86cf01767fafbee350dfc35f6.patch
patch -p1 <./36cc2b609f1f8aa86cf01767fafbee350dfc35f6.patch
patch -p1 <../baresip_0.6.1-1build4.debian/debian/patches/1001_gcc7_compat.patch
patch -p1 <../baresip_0.6.1-1build4.debian/debian/patches/1002_system_header_locations.patch
patch -p1 <../baresip_0.6.1-1build4.debian/debian/patches/2001_drop_libre_so_check.patch
make CC=cc
sudo cp ./bv32.so /usr/lib/baresip/modules/
sudo cp ./amr.so /usr/lib/baresip/modules/
sudo ldconfig
```
If the last two copy commands do not give any error, Baresip has a non-broken AMR-WB module and BV32 can be enabled now. To do so, you have to start Baresip once, which creates the configuration and account files in your home directory. Then, you edit
```
gedit ~/.baresip/config
```
and uncomment at least `bv32.so` (and `amr.so`, and other codecs you like).

Then, you have to create an account with your VoIP/SIP provider; see the last line for an example:
```
gedit ~/.baresip/accounts
```
If you do not specify any codec, all enabled codecs are offered automatically.

One last piece of advice: If your telephony provider supports IPv6 and your current Internet connection offers IPv6, you should go for
```
baresip -6
```
otherwise, Baresip uses IPv6 for SIP but included an IPv4 in SDP, which created one-way audio in my case. Happy testing.

Although this Wiki page is not part of this Asterisk codec module, if you face any issues with this guide, do not hesitate and report an issue. However, remember that the steps above are for Ubuntu 20.04 LTS or Baresip 0.6.4 and below. With newer releases, Baresip does not include BV32 anymore, and its build system changed completely from `make` to CMake.