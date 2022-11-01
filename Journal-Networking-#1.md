* The goal for this lab was to gain some experience using a few fundamental tools when working with networks in windows 
* Windows command is able to be used for investigating and configuring a windows network. 
* This whole lab was done through a command prompt in Student VM. 
* Step one was to ping your IP address to see how long it will take to reach other sites, to do this this I typed in “ping champlain.edu”
* The results showed how many packets were lost in my case there were 0 packets lost. 
* Google was they pinged by increasing the number of bytes so it would refuse it. 
* To trace the network traffic to UVM “tracert [www.uvm.edu](http://www.uvm.edu/)” was typed 
* We did the same steps for the University of Kyiv. 
* Using a list from wikapedia that listed all the top level domain country codes we were able to see how many stops along the way tracert took for both universities and the countries they stopped in.
* Getmac is a helpful tool that allows you to see the mac address of network interfaces, in my case there wern’t any errors. 
* To get the name of my computer I typed hostname, mine was Remstuext010.champlain.edu in  order to confirm I right clickedd on windows and went to the system. 
* Netstat displays active TCP connections. 
* To find the specific protocol statistics I typed “netstat -e -t 5” 
* I was able to see the network configuration values, DHCP and DNS settings by typing “Ipconfig”
* I then pingeed the IP to get more information.