I have built a virtual machine that was pretty easy to set up and very intuitive. The instructions were perfectly clear from the start, and the results were satisfactory. Also, make sure when setting up from scratch that your VM doesn't take up so much physical memory(use what is recommended). Also, try to play around with the screen resolution to fit if you are in an entire window.

9/13/21 
Starting up the machine was not that complicated. All you had to do was find the file in the My PC section of the file explorer and then copy and paste it to a folder you could easily locate. Once you do all of that, you click the open virtual machine, and then you chose the file from earlier to select. Once the OS has started it will generally take a few minutes as it completes a series of updates, and then you are good to go.
 
Lab 2a:



9/21/21
In this lab, I looked at all the processor information. I also learned how to view this information in the command prompt, we also looked at the information in the task manager. Both views were equally comprehensive. 

10/4/21 
Today I looked at the specs for the system hard drive. We examined how much capacity was on the drive, and how this capacity is maintained. I also learned about SSD's and their primary functions and how they are becoming the norm.  

Lab 6:
The task that we did in lab 6 was to examine the properties of the system's hard drive. We also examined in the label how much information the hard drive could store in the command prompt with the "wmic logicaldisk get Size" which displays the total size of the disk. 

Lab 5: 
In this lab, we used volatility to inspect the system's memory dump to examine what information we could find. To execute a volatility program in the terminal you have to use the command "vol.exe  -f xp-laptop-2005-07-04-1430.img pslist". The "pslist" command displays the process running on the system. 
The "hashdump" command displays memory inside processes. The "cmdline" displays a command line to analyze memory. The process of extracting a memory from a dump is to use the command "procdump" to extract and designate a place for the dump file. 

Lab 4:
In lab 4 we examined the information about our system processor in the task manager. To launch the task manager you have to press the keys CTRl+ALT+DEL which will take you to a menu where you will click task manager which will open the task manager window. The "wmic cpu" command is used to extract information about your processor in the command prompt. 

Lab 8:
The whole point of the lab was to use and familiarize myself with the system internals tools and examine certain processes. Private Bytes are the actual bytes allocated by your app, including pagefile usage. in general, private bytes are the overall committed memory. while the working set refers to the memory that is backed by RAM. To run the du program you have to type into the command prompt and to run the -c -l commands you have to initialize it in the command prompt and it will display a set of options. 

Lab 9: 
In this lab, we thoroughly examined all the accessibility options our machines had to offer. To adjust the text size in windows you have to go into settings and go into text and there you will see the text size preferences. If you want to use the color filter options you have to again go into settings and select accessibility and go to the color filter menu. To turn on the sticky keys feature the simple way to do that is to hit the shift key 5 times and hit yes when the menu pops up to turn on the sticky keys. \

Lab 10A:
In this lab we were looking at network and system internal tools.  to use the ping, nslookup, and traceroute commands you have to type them into the command prompt with their appropriate phrases. Ping allows you to ping a server or website to display information. Nslookup is used to obtain the mapping between domain name and IP address, or other DNS records. traceroute is a route trace protocol in the command prompt. 

Lab 10b:
What we did in this lab is look at TCP view. To run this and whois you must put in the command prompt and use the server address or name when typing up the command. 

Lab 11b: 
IN this lab we looked at the command prompt for Linux and how to use the commands in the prompt. To use the man command is used to display all the commands that can be used in the terminal. The sudo command is used to run programs as another user. The Grep command is used as a file utitliy. 

Lab 12: 
In this lab we practice scripting for the PowerShell console to collect forensic data from our virtual machine. To run the PowerShell program you must go into the start menu and go into the windows accessories folder and select the program. To set an execution policy you must type executionPolicy and then specify what you want the policy to be. 

Lab 13a:
What we did in this lab was examine and edit user account polices. To access these polices you must type secpol.msc and press enter to display the user account polices of the machine. To Display these polices you must go Under Security Settings of the console tree, do one of the following: Click Account Policies to edit the Password Policy or Account Lockout Policy. To set a password lockout you must go under settings and look for passwords to modify the polices. 

Lab 13b: 
What we did in this lab was mess wit Linux file permissions for all files and there directories. To display the file permission's you must type ls -l in the console to display this information about the file. To use the chmod command you must type chmod into the console and then type the file permission you want to change. To us the chown command you must type in chown and then list the file you want to change the ownership and permission of. After you do this you can verify the new ownership with the ls -l filename command.