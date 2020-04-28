# Project Video
[Demo Video](https://github.com/cu-ecen-5013/final-project-rmuchmore/blob/master/ECEN5013_Embedded_Linux_Final_Project_Demo.mp4)  
  
# Outline
[Demo Presentation](https://docs.google.com/presentation/d/1P9B1NaG38h0P3nX4_gUcgT3OQQCqGNwqT6gHb1nzo6o/edit?usp=sharing)  
* Show BBB with connections used for development.
* Development environment.  Host ran a Ubuntu virtual machine.  Host used buildroot to create root file system, kernel, etc.  Output of buildroot was an SD card image.  Copied image to Windows and used Rufus to copy image to SD card.  Powered BBB with 5V supply.  Connected serial port from BBB to host to see kernel boot messages.  Connected host to BBB over network with TeraTerm.
* Show CAN port initialization during boot.  CAN port hardware made available through DTS patch.  CAN driver loaded with init script during boot.  CAN interface brought up with network script.  Need to sequence driver script before network script.
* Setup loopback on can0 port.  Send and receive data using cansend and candump utilities.
* Show diagram of attempted connection vs. diagram of required connection.
* Run vehicle simulation and scan tool to demonstrate connection to a vehicle.

# Challenges
* Bringing up an interface that is not supported by default.  This required a significant about of background research.    
* Misunderstood how to connect the CAN ports together to validate communication.  

# Lessons Learned
* Order parts that might be needed at the beginning of the project, regardless of whether they get used.  
* Have a backup plan if some piece of the project doesn't work within the scheduled time frame.  