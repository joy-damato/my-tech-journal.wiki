# Lab 2: Processors

Joy Damato
SYS-140-01

Accessing Data in Memory

There has been quite a bit of discussion about how data is copied into physical memory, but what does that look like when a literal copy of the data and operating system is stored in memory.  In this lab, a tool called “volatility” will be used to view the contents of memory.  The contents of physical memory can be dumped into a file.  During a forensic investigation or cybersecurity incident, it is best to collect RAM as soon as possible.  Also, what you will see in this memory dump would be lost if the computer was restarted so it is important to keep a machine running, when possible, to capture memory.
Lab Preparation

Login to your virtual Windows computer that was assigned to you.  All the instructions below refers to that Windows computer.

DO NOT REMOVE CONTENT FROM THIS FILE, ADD YOUR SCREENSHOTS AND ANNOTATIONS UNDER EACH SUBMISSION.  

Use uniform arrows or boxes to annotate screenshots.  Do not use hand drawn arrows or symbols.
Lab

Click on Start and open “AVG Secure Browser”

Download the zip file:

https://tinyurl.com/y2oer8p4

You will receive a message that Google can’t scan it for viruses, there are none so please click “Download anyway.”

You will receive a warning from your browser after the download so click “Keep.”

Then click the arrow next to the download and select “Show in folder”

Double-click on the file downloaded.

Unzip the file and pay attention to the location where it is stored by clicking on “Extract” with the pink banner and then click “Extract All” when it appears.

Keep the option selected “Show extracted files when complete.

Click “Extract”

When it finishes, the two files within the zip file will appear:

Click in the title bar and type:

cmd

And hit enter.  That will open the command prompt inside the folder. (Nice little shortcut. :)


When the command prompt opens, type:

dir

Which will show a list of files and folders in the current directory.  In this lab, there are only two files present.



The Fun Begins
What you are about to learn begins the process of learning to be ethical cybersecurity professionals and people.  Do not attempt this without the proper authority or to show off what you’ve learned.  It will get you into trouble if used improperly (legal trouble or trouble here at the college).  It is fun and exciting but use your skills and what you learn for good, not to boost your ego.

While in the command prompt, you are going to use the tool Volatility to extract data from the image.  First you will extract a list of running processes that were running when this “memory dump” was performed back in 2005.

Type the command:

vol.exe  -f xp-laptop-2005-07-04-1430.img pslist

And wait a few moments.  The “pslist” will list running processes.
Pay attention to the headers when you run a command so you know what data is in the columns.  Offset is how Volatility refers to the area of memory where the process is located.  Pid is the “Process ID” and “Hnds” are the “Handles” or open files, libraries, etc. for the process.


SUBMISSION: Annotate the memory address of the process for Firefox).  
0x8133d810

SUBMISSION: Type how many Handles are open for Firefox?
189

SUBMISSION: Type the Process ID for Firefox?
3276


When you are listing processing, knowing the full path to each process is essential during an investigation to locate where malicious files may be running from, find locations of other files associated with malicious code, etc.  The full path to cmd.exe is:  C:\Windows\System32\cmd.exe for example.  If you found cmd.exe running from C:\ProgramData\, that is a problem.

Run the command:

vol.exe  -f xp-laptop-2005-07-04-1430.img cmdline

To print the paths to each process.

SUBMISSION: Annotate the full path to the Firefox program?
C:\Program Files\Mozilla Firefox\firefox.exe

Here is where your ethics will be put to the test and not want to show off your skills.

Run the command: 
vol.exe -f xp-laptop-2005-07-04-1430.img hashdump

That will print the hashes of passwords to the screen.  That is why it is important to restart your computer after each use when sharing a computer.  Otherwise, someone could come along, steal your hash and then try to crack your password.  You’ll look at that in forensics courses and in SEC-250, next semester.  The hashes are the long string of hex characters.


SUBMISSION: Annotate the hashes for the user Sarah.
1006:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::

Here is another interesting one.  The image you are analyzing was designed for this purpose.  It is supposed to be able to find the Firefox process and extract the actual file from memory.  With a memory dump, the Firefox program is copied from hard disk and placed into memory so you can extract the original file.

Run the command:

mkdir firefox

That will create a file named “firefox”  use the “dir” command to list the current directory and you should see the directory “firefox” along with the two files you extracted from the zip file.  Get used to creating directories and storing the appropriate information in that directory.

vol.exe -f  xp-laptop-2005-07-04-1430.img procdump -D firefox/ -p PID

Replace “PID” with the Process ID for Firefox. 

After it is done, type:

dir  firefox

You should see output like below:




SUBMISSION: Annotate the file that was extracted.  It should be the same size as the file in the above screenshot that starts with executable.XXXX.exe.  The XXXX will be the process ID.


In your forensic and cybersecurity courses, you will learn why this is so important. The “procdump” module allows extracting a process from memory like a malicious file so it can be analyzed.

What if, however, you accidentally deleted a file?  You could use a tool like volatility to try and find it.  There is sooooooo much more Volatility can do.  Best of all, it is written in Python and you can add your own modules. :)  More on that as you progress through the CNCS and Forensics program.

Play around with volatility.  Run the command:

vol.exe -h

It will list a lot of options of what you dump in memory.  It has come a loooong with features since I stopped using it back in 2012 when I left the field of incident handling.  That is, analyzing computers for malicious activity.
