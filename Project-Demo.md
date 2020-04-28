# Project Video
[Demo Video](https://github.com/cu-ecen-5013/final-project-rmuchmore/blob/master/ECEN5013_Embedded_Linux_Final_Project_Demo.mp4)  
  
# Outline
[Demo Presentation](https://docs.google.com/presentation/d/1P9B1NaG38h0P3nX4_gUcgT3OQQCqGNwqT6gHb1nzo6o/edit?usp=sharing)  
* Project Background
* Development Environment - Host ran a Ubuntu virtual machine.  Host used buildroot to create root file system, kernel, etc.  
* H/W Platform and Connections - Output of buildroot was an SD card image.  Copied image to Windows and used Rufus to copy image to SD card.  Powered BBB with 5V supply.  Connected serial port from BBB to host to see kernel boot messages.  Connected host to BBB over network with TeraTerm.
* Controller Area Network (CAN) Driver and Interface - CAN port hardware made available through DTS patch.  CAN driver loaded with init script during boot.  CAN interface brought up with network script.  Need to sequence driver script before network script. Send and receive data using cansend and candump utilities.
* On-Board Diagnostic 2 (OBD2) Protocol - Show message format in CAN frame.
* Run vehicle simulation and scan tool to demonstrate connection to a vehicle.

# Challenges
* Bringing up an interface that is not supported by default.  This required more time that expected to do background research.  
* Misunderstood how to connect the CAN ports together to validate communication.  

# Lessons Learned
* Order parts that might be needed at the beginning of the project, regardless of whether they get used.  
* Have a backup plan if some piece of the project doesn't work within the scheduled time frame.  