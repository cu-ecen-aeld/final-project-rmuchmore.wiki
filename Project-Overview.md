# Overview
The project will use an embedded Linux H/W platfrom.
The embedded system will connect to a vehicle's On-Board Diagnostic 2 (OBD2) port.
The OBD2 port is connected to the vehicle's Emission Control Unit (ECU).  
The ECU controls the check engine light on the vehicle's dashboard.
![CAN Bus](https://github.com/cu-ecen-5013/final-project-rmuchmore/blob/master/Check_Engine_Light.jpg)  
The interface to the ECU is a Controller Area Network (CAN) bus.
The Beagle Bone Black platform has hardware peripheral support 2 CAN ports.
The embedded system will collect sample data from the vehicle.  
The initial setup will be a loopback between CAN ports on the BeagleBone Black.  
This setup will be used to validate the CAN interface functionality.  

![Block Diagram](https://github.com/cu-ecen-5013/final-project-rmuchmore/blob/master/ECEN5013_Final_Project_Block_Diagram.png)  

![CAN Bus](https://github.com/cu-ecen-5013/final-project-rmuchmore/blob/master/BBB_CAN_BUS.jpg)  

[Project Details](https://docs.google.com/document/d/1VfBm_7fNZaXQ5xkYhtyY32goEki5RdM7o48VoqBGcxQ/edit?usp=sharing)

# Target Build System
The buildroot build system will be used for the project.

# Hardware Platform
The project will use the BeagleBone Black (BBB) H/W platfrom.  
[BBB github](https://github.com/beagleboard/beaglebone-black)  
[Beagle Bone General](https://github.com/beagleboard)  
[BBB H/W Support - ECEN5013](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Beaglebone-Black-Hardware-Support)  

# Open Source Projects Used
[VirtualBox](https://www.virtualbox.org/) - Virtual Linux machine v6.1  
[Ubuntu](https://ubuntu.com/) - Ubuntu Linux for Virtual machine v18.03  
[buildroot](https://buildroot.org/) - Linux kernel build tool v2019.05.x  
[Eclipse](https://www.eclipse.org/) - Integrated Development Environment for Linux  
[GNU](https://www.gnu.org/) - Toolchain for Cortex ARM-A8   

# Previously Assigned Content
Ended up using the socket server as a base for the vehicle simulation app since the CAN interface was not completely functional.

# Previously Discussed Content
None

# New Content
Linux kernel build for BeagleBone Black  

## General CAN Bus Info  
[Wikipedia CAN Bus](https://en.wikipedia.org/wiki/CAN_bus)  
[Kvaser CAN Tutorial](https://www.kvaser.com/can-protocol-tutorial/)  
[BBB CAN Bus](https://nanopdf.com/download/dcanonbeaglebone_pdf)  
  
## DTS to enable CAN ports  
[TI Pin Mux Tool](http://www.ti.com/tool/PINMUXTOOL)  
[Example DTS Patch](https://github.com/MohitRane8/buildroot-assignments-base/blob/hw-beaglebone-black-uart/base_external/patches/linux/0001-Added-UART-1-4-and-5-support-for-BeagleBone-Black.patch)  
[CAN DTS Example](http://www.embedded-things.com/bbb/enable-canbus-on-the-beaglebone-black/)  
Add the patches directory to the global patch directories.  Use a space to separate directories.  
make menuconfig  
  Build options -> global patch directories ../base_external/patches  
  
## CAN Driver  
CAN driver included in the kernel  
make linux-menuconfig  
  Networking support -> CAN bus subsystem support -> CAN Device Drivers -> Bosch C_CAN/D_CAN devices -> Generic Platform Bus based C_CAN/D_CAN  
  
## CAN Application  
CAN tool includes in the kernel  
make menuconfig  
  Target packages -> Networking applications -> can-utils  
The ip application is a link to busybox.  This version of ip does not set the can interface bitrate correctly.  Need to use a different ip application.  Add iproute2 to the build  
make menuconfig  
  Target packages -> Networking applications -> iproute2  
  
## Bringing up the CAN interface  
[TI CAN driver guide](https://processors.wiki.ti.com/index.php/AM335X_DCAN_Driver_Guide#Files)  

## CAN Transceivers  
[waveshare SN65HVD230 CAN Board](https://www.amazon.com/gp/product/B00KM6XMXO/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)  
  
## On-Board Diagnostics 2 (OBD2) info  
[CAN OBD2 Protocol](https://github.com/Edragon/OBD/tree/master/ISO%2015031)  
[OBD2 Messages](https://www.csselectronics.com/screen/page/simple-intro-obd2-explained/language/en)  

# Shared Material
None

# Source Code Organization
Project, Kernel, and Source will be hosted here:  
https://github.com/cu-ecen-5013/final-project-rmuchmore  
The kernel is being built using buildroot 2019.05.x.  
There is 1 external package, aesd-final, being added to the kernel.  
[aesd-final](https://github.com/cu-ecen-5013/final-project-rmuchmore/tree/master/base_external/package/aesd-final)  
There is a DTS patch to enable the CAN ports.  
[DTS Patch](https://github.com/cu-ecen-5013/final-project-rmuchmore/tree/master/base_external/patches/linux)  
There are scripts to bring up the CAN ports on boot.  
[Boot Scripts](https://github.com/cu-ecen-5013/final-project-rmuchmore/tree/master/base_external/rootfs_overlay_beaglebone)  

# Group Overview
Me, Myself, and I

# Student Video Demos
[Demo](https://github.com/cu-ecen-5013/final-project-rmuchmore/wiki/Project-Demo)  

# Schedule page
[Schedule](https://github.com/cu-ecen-5013/final-project-rmuchmore/wiki/Schedule)