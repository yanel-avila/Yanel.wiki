* The goal of this lab was to gain some knowledge about I/O properties of various devices in Linux , and to also gain some experience using tools in Linux. 
* First we had to access our Linux virtual machine. In my case I had forgotten my password so I had to create a new one. 
* Once I finished installing a brand new one I launches it in the VM 
* I then went into the terminal and installed htop iotop. 
* We used the sudo command to get the I/O monitoring feature. 
* Once it launches the system showed me with the top two bars that helped me analyize if the system was struggling with the disk or not. 
* I then ran a command to list the I/O ports. 
* A lot of them weren’t reconizable since they were associated with system devices such as controllers on the motherboard. 
* I then installed the iostat command which is a command in Linux for monitoring system I/O stats for devices and partitions. 
* I then moved on and installed ioping which is a tool that monitors the I/O latency in real time. In this case the ioping tested the hard drive I/O performance. 
* Finally I attempted various times to run sysbench, however, it was’t working for my computer and kept saying “error.” 
Overall this lab was pretty straightforward. 
