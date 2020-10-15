# SYS140 - Week 7

## Instructions: (Follow instructions carefully!)


Your submission will be in GitHub.  If you copy and paste the questions below with asterisks, it will automatically bold those questions for you.  

Suggestion: put the questions and answers in a separate document and then post to a GitHub page when you are done.

Reminder that the use of GitHub is so you can create a portfolio of your work and always have access to the information.  You’ll be using GitHub in other classes in this program the remainder of your academic career.
Preparation 
Login to your Windows 10 VM and use the AVG Secure Web Browser to download the tools for this lab.
Download and run the tools and answer the questions for each tool. 
The download site for SysInternals is https://docs.microsoft.com/en-us/sysinternals/.  You will have to navigate through the site to find each of the tools below.
Objective

In this lab you run some of the Windows Sysinternal tools dealing with processes, files and disks. Before running the tools you should read the pertinent sections in the Windows Sysinternals Administrators Reference Book (You will be prompted to enter your Champlain credentials to access the e-book).
Processes
Process Explorer
 
DISCUSSION: Sometimes it is necessary to look at what is happening with processes that are running on Windows.  Viewing the CPU processes and determining which ones are using the most memory is a very common task.  Some rogue malware may use a lot of CPU but those are the aggressive Fake AV and ransomware.  The malware written by professionals may not be so easily detected or use hardly any CPU.  Spambots can send dozens of emails in a few seconds without any noticeable performance problems.

There have been times when an svchost.exe process was using 99% of the CPU at startup, but there were about 30 svchost processes running. How do you tell what is really going on? Process Explorer is a great tool to use.

Run Process Explorer with administrative rights in your Windows 10 VM. Answer the following questions.  Be sure you have the text in bold below in your GitHub submission AND the answer underneath.


**Process Explorer**

** 1. Which process (other than System Idle) is using the most CPU? (Click on the CPU tab to sort by the most used)  How much is it using?**
**NOTE: This will change in real-time so use whatever is showing up the most often.**
**NOTE: System Idle Process is **not** a real process.  It is how idle your Processor is on the system.**

The process that is using the most CPU besides system idle is procexp64.exe and it is using ~10 CPU.

** 2. Which Process is using the most memory (Private Bytes and Working Set combined)? How much of each?**

The process that is using the most memory is AVGBrowser.exe and 75,992 K private bytes and 148,832 K working set.

 **3. What are “Private Bytes” and “Working Set?”  How are those relevant to the question in this assignment?**

**CITE the source(s) where you found the response to the question above.**

“Private Bytes: Shows the size, in bytes, that this process has allocated that cannot be shared with other processes.
Working Set: Shows the size, in bytes, in the working set of this process. The working set is the set of memory pages that were touched recently by the threads in the process”

These are both relevant to this assignment because they are showing how much space is being taken up by the application or process.

Source: https://social.technet.microsoft.com/Forums/windowsserver/en-US/1f6dbf1c-17b0-46d2-89e9-a891ab533a4d/what-is-the-meaning-of-private-bytes-and-working-set-columns-of-process-explorer-?forum=winservergen 


**4. What options does Process Explorer offer that Task Manager does not?**

Process Explorer shows detailed information about each process that is being run, provides each process’s usage of CPU, allows the user to kill or suspend a process, gives a process priority, and many more but those are some examples.
Autoruns
 
DISCUSSION: There are a lot of programs that autostart when you load Windows.  Some are required, but others are loaded by the manufacturer that you didn’t even know existed.

Malware, the garden variety kind, will put itself into the startup folder so it can be reactivated on a reboot so this tool is useful for capturing that information..
Preparation 
Download Autoruns on your Windows 10 VM

Extract and run the Autoruns file (Autoruns64) and select the Everything Tab.

Be sure you have the text in bold below in your GitHub submission AND the answer underneath. 

**WARNING: MY ANSWERS ARE DIFFERENT THAN THE RESULTS BECAUSE I DID THE LAB ON MY MACBOOK WITH THE VIRTUAL WINDOWS MACHINE AND THEN REDID IT ON MY LAPTOP THE SCHOOL GAVE US!**

**Autoruns**

**1. Look through the entries.**

**2. Click the Logon Tab. How many “Auto Entry” results do you see?**

I see three; HKLM\SYSTEM\CurrentControlSet\Control\SafeBoot\AlternateShell, HKLM\SOFTWARE\Microsoft\ActiveSetup\InstalledComponents, and HKLM\SOFTWARE\Wow6432Node\Microsoft\ActiveSetup\InstalledComponents.

**3. Look through all of the entries that startup at Logon. Find three to do some research on. What information can you find out about those processes after performing an online search?**
NOTE: This is to help you start the process of learning to find out how to analyze your computer system.


**CITE the source(s) where you found the response to the question above.**

For HKLM\SYSTEM\CurrentControlSet\Control\SafeBoot\AlternateShell, this process “lists the name of the alternative environment used when the Safe mode with Command Prompt option is selected.”

For HKLM\SOFTWARE\Microsoft\ActiveSetup\InstalledComponents, “this is the root key containing all things Active Setup.”

For HKLM\SOFTWARE\Wow6432Node\Microsoft\ActiveSetup\InstalledComponents, the “permissions on the Active Setup\Installed Components registry key must only allow privileged accounts to add or change registry values.”

Sources: https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-2000-server/cc976124(v=technet.10)?redirectedfrom=MSDN 

https://helgeklein.com/blog/2010/04/active-setup-explained/#hklmsoftwaremicrosoftactive-setupinstalled-components 

https://www.stigviewer.com/stig/windows_8_8.1/2016-12-19/finding/V-32282 

**4. Right-click on a startup entry. What options are available to you? What do they mean?  In the screenshot below, I did a right-click on the entry “Java” the questions “What do they mean?” is asking what the options in the context menu mean (“Delete”, “Copy”, etc.)**

I right-clicked on AVG Secure Browser and I got a few options. The options that I got look very similar to the ones that are shown in the screenshot except verify image is the only option that is not available because AVG Secure Browser is an application.
 
 **5. Export the results of autoruns into a CSV file. Upload the CSV file as a separate file when you submit your link for this assignment**

**NOTE: Why is it important to save the data to a CSV file?  Comma-separated Values (CSV) provides a format that makes it easy to view the data in a spreadsheet so it can be sorted and searched.  CSV also provides a unified format to make it easy to parse using scripting and programming languages.  NOTE: Even though it is called “Comma-separated Values,” you can have the data separated by other values besides a comma.**

**Take a moment to look inside the file to see the formatting.**

It is important to save data to a CSV file because CVS files are plain text files, making them easy to organize large amounts of data. 
Disk Utilities
 
DISCUSSION: Have you ever found that your hard drive is running out of space and you can’t figure out which directory is using the most data?  Du can come to your rescue, but you need to run it from the command prompt.

Be sure you have the text in bold below in your GitHub submission AND the answer underneath. 

**DU **
**Preparation:**

**1. Download DU from the sysinternals website**

**2. Open the folder where you extracted the du program.  In the URL bar, type:

cmd
This is just one of the best CPUs on the market right now.

and that will open the command prompt in the current directory to complete this lab.

Paste the following line into the command prompt:**
 
    du –c “c:\Program Files\*”
 
**3. What information does this give you? How useful is this? Only handwritten submissions are required here. (1 point)**
 
That command shows me the path, CurrentFileCount, CurrentFileSize, FileCount, DirectoryCount, DirectorySize, DirectorySizeOnDisk. I think this information is useful because if your computer is running out of storage, you can find out the exact numbers of what is taking up storage.

**4. Add a 2 level search by adding “–L 2” to the command line after the command you typed in #2**
 
**5. Is this more useful? How would you use this tool to track down where your disk is filling up?**

I think this is more helpful because it shows a list of all the commands that you can run with the application DU. I feel that this is helpful in the scenario where you forget the commands needed for the application . You can use this tool to track down where the disk is filling up because there are specific commands for what you are looking for.


SUBMISSION SUMMARY:
    • Answers to questions #1 through #4 in ‘Processes’
    • Answer to questions #3 and #6 in ‘Autoruns’
    • CSV file from question #5 in ‘Autoruns.’  Upload it along with the link to your GitHub submission for this week.
    • Answers to questions #3 and #5 in ‘Disk Utilities’
