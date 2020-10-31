# Week 8 Journal
## Chapter 14: Introduction to Operating Systems

**32-Bit vs 64-Bit Operating Systems:**
- 32-bit architecture
  - A device that has a processor that can handle 32 bits at one time
- 64-bit architecture
  - A device that has a processor that can handle 64 bits at one time

**Table: 32-bit and 64-bit Windows**

| **32-bit Windows** | **64-bit Windows** |
| ------------------ | ------------------ |
| 32-bit or 64-bit processor | 64-bit processor |
| 4 GB RAM limitation (that is, the operating system can view no more even if more RAM is installed) | Up to 2,048 GB RAM supported, depending on the version of Windows used |
| 32 bits processed at a time | 64 bits processed at a time |
| 32-bit drivers required | 64-bit device drivers required, and they must be digitally signed |
| 32-bit applications and some support for older 16-bit applications | 32- or 64-bit application support; 16-bit application support using the Program Compatibility Wizard or downloading and using Windows XP Mode in Windows 7; use the Program Compatibility Troubleshooter to help with running older applications |
| Use of DEP (Data Execution Prevention), which prevents a specific type of security attack by using both hardware and software technology | "Always -on" DEP support for-bit processes |
| N/A | Protection for the operating system kernel (the core of the operating system), better support for multiple processors |

- RAM limitation
  - The maximum amount of memory that an operating system can recognize
  - Even if a system has more installed, the operating system will not be able to use that extra memory

**End-of-life Concerns:**
- End-of-life
  - A term used with hardware or software that typically means the vendor no longer supports the product
- Consequences of end-of-life
  - Security threats - the operating system becomes far more vulnerable to security threats
    - An operating system that is no longer supported by a vendor can present a problem in that it becomes a risk to the business due to lack of security updates
  - Software incompatibility - software vendors often cannot guarantee that new applications will be compatible with older operating systems
  - Compliance issues - regulated industries, such as health care and e-commerce, deal with sensitive data
    - It is dangerous to entrust critical information to an outdated and possibly insecure system
  - Operating costs - it costs a lot to maintain and fix bugs in unsupported software
  - Performance and reliability - software, as it ages, can grow slow or fail to always perform as expected

**Update Concerns:**
- Potential problems with updating operating systems
  - Insufficient hardware - normally, a new operating system requires better hardware than the previous version
    - Hardware requirements should be checked before doing an upgrade
    - Insufficient hardware may cause a new operating system to run slowly
    - Often a fast processor and more memory are required, but other components may also need to be upgraded
  - Setup errors and freezes - such problems could be caused by insufficient disk space, RAM, or drivers
  - Drivers - often cause trouble related to operating system upgrades
    - Unfortunately, sometimes vendors don't update their drivers to work with the newest systems, and this may mean you need to buy a new card or other component
  - Application incompatibilities - there are some workarounds that can be tried to get an older application to work with a new operating system, but sometimes the best course of action is to upgrade the application to a compatible version
  - Data loss - can be tragic, but it is the most preventable of all possible problems
    - User data should be stored on a different partition or physical hard disk, a different server, or in the cloud and backed up regularly

**Compatibility Concerns:**
- Compatibility
  - A feature of hardware or software that allows functionality on multiple models
- Forward compatibility
  - A design feature in software that means a system should be able to accept input intended for a later version
- Upward compatibility
  - A technique used by a software manufacturer when a product is designed in such a way that it can accept input intended for a future version
  - Another name for forward compatibility
- Backward compatibility
  - In software, the ability of an application to run on older operating systems
- Extensible software
  - Software that is easily upgraded

**Filenames and Extensions:**
- Subfolder
  - A folder contained within another folder that might also be called a subdirectory
- Subdirectory
  - A directory contained within another directory,
  - Also called subfolders
- Library
  - Windows storage that is similar to a folder but that is automatically indexed for faster searching
- Extension
  - In operating systems, the three or more characters following the filename and a period (.)
  - Associates the file with a particular application that executes the file

**Table: Common file extensions**

| **Extension** | **Purpose or application** |
| ------------- | -------------------------- |
| AAX | Audible enhanced audio file |
| AI | Adobe Illustrator or Corel Trace file |
| BAT | Batch file, for executing commands from one file |
| BMP | Bitmap file |
| CAB | Cabinet file, a compressed file that holds operating system or application files |
| COM | Command file, an executable file that opens an application or a tool |
| DLL | Dynamic Link Library file, contained executable code that can be used by more than one application and is called upon from other code already running |
| DOC or DOCX | Microsoft Word file |
| DRV | Device driver, a piece of software that enables an operating system to recognize a hardware device |
| EPS | Encapsulated PostScript file |
| EXE | Executable file, a file that opens an application |
| GIF | Graphics interchange file |
| HLP | Windows-based help file |
| INF | Information or setup file |
| INI | Initialization file, used in older Windows environments |
| JPG or JPEG | Joint Photographic Experts Group graphics file |
| MPG or MPEG | Movie clip file |
| ONE | Microsoft OneNote file |
| PCX | Microsoft Paintbrush file |
| PDF | Adobe Acrobat portable document format file |
| PNG | Microsoft Paint or Snipping Tool graphics file |
| PPT or PPTX | Microsoft PowerPoint file |
| RTF | Rich text format file |
| TIK or TIFF | Tag image file |
| TXT | Text file |
| VXD | Virtual device driver |
| WPS | Microsoft Works text file |
| WRI | Microsoft WordPad file |
| XLS or XLSX | Microsoft Excel file |
| ZIP | Compressed file |

**Table: Windows Explorer display options**

| **Windows 7 option** | **Explanation** |
| -------------------- | --------------- |
| List | File/folder name shown |
| Details | File/folder shown with size, extension, and modification date |
| Small icons | Small graphics with the file or folder name shown under the icon |
| Content | Reduced size icons with file/folder contents shown |
| Tiles | Multiple columns of file/folder icons with name, application, and size shown |
| Medium icons, large icons, extra large icons | Varying size file/folder icons |

**Introduction to Windows Control Panel Utilities:**
- Control panels
  - A Windows utility that allows computer configuration such as adding or removing software, adding or removing hardware, configuring a screen saver, adjusting a monitor, configuring a mouse, installing networking components, and so on

**Table: Common Windows 7 Control Panel categories**

| **Control Panel category** | **Subcategory** | **Function** |
| -------------------------- | --------------- | ------------ |
| System and Security | Backup and Restore | Save or restore files and folders to or from a different location |
| | System | View basic computer properties, such as RAM, processor type, and computer name |
| | Windows Update | Customize how updates are received and installed | 
| | Power Options | Configure power saving modes |
| | Administrative Tools | Free up hard disk space, manage hard drive partitions, schedule tasks, and view event logs |
| | Action Center | View personal information, view a history of computer problems, view performance information, configure backup, troubleshoot problems, and restore the computer to a previous point |
| | Windows Firewall | Enable and customize security features |
| | Windows Update | Customize how updates are received and installed |
| | Windows Defender | Scan the computer for unwanted software
| | BitLocker Drive Encryption | Change or use encryption options |
| Network and Internet | Network and Sharing Center | Check the status and modify network-related settings as well as share files, folders, and devices on the network |
| | Internet Options | Customize Internet Explorer |
| | People Near Me | Configure the computer for software such as Windows Meeting Place |
| | Sync Center | Synchronize mobile devices or network shares |
| | HomeGroup | View and change sharing and password options | 
| Hardware and Sound | Devices and Printers | Add/remove/configure/remove devices, scanners, cameras, printers, and mice as well as access Device Manager |
| | AutoPlay | Change how media is automatically handled when a disc, flash drive, or type of file is added or inserted |
| | Sound | Manage audio devices and change sound schemes |
| | Power Options | Configure power saving modes |
| | Keyboard | Customize keyboard settings |
| | Phone and Modem Options | Install a modern and control modem and pone dialing properties |
| | Game Controllers | Add, remove, and customize USB joysticks, gamepads, and other gaming devices |
| | Pen and Input Devices | configure pen options for a tablet PC |
| | Color management | View/change advanced color settings on disc plays, scanners, and printers
| | Tablet PC Settings | Configure tablet and screen settings on a tablet PC
| | Display | Adjust resolution, configure an external display, or make text larger/smaller |
| | Bluetooth Devices | Install, configure, and adjust Bluetooth wireless devices |
| Programs | Programs and Features | Uninstall and change programs as well as enable/disable Windows features such as games, Telnet server, Telnet client, TTP client, and print services |
| | Windows Defender | Scan the computer for unwanted software |
| | Default Programs | Remove a startup program, associate a file extension with a particular application, or elect the program used with a particular type of file |
| | Desktop Gadgets | Add/remove/restore desktop interactive objects |
| Mobile PC | Windows Mobility Center | Adjust laptop screen brightness, audio volume, wireless enabling and strength status, presentation settings, and external display control |
| | Power Options | Used on laptops to configure power saving modes |
| | Personalization | Assign visual and sounds such as the Windows theme used |
| | Tablet PC Settings | Used on mobile devices to calibrate the screen, set tablet buttons, and control screen rotation |
| | Pen and Input Devices/Touch | Used on laptops to change pen settings, enable flicks, change touch input, and change handwriting settings |
| | Sync Center | Configure synchronization options, view sync settings, conflicts, and results, and manage offline files |
| User Accounts and Family Safety | User Accounts | Add, remove, or modify accounts on the computer |
| | Parental Controls | Create a user that has security control settings available for children |
| | Windows CardSpace | Manage relationships and information such as a user ID and password for websites and online services; the personal card information is kept encrypted on the local hard drive |
| | Credential Manager | Store username/password in a vault for easy logon to sites and/or computers |
| Appearance and Personalization | Personalization | Assign visuals and sounds such as the Windows theme |
| | Taskbar and Start menu | Customize the Start menu and taskbar by adding or removing icons |
| | Fonts | Customize available fonts |
| | Folder Options | Configure how folders are viewed and acted upon, included what files are seen |
| Clock, Language, and Region | Date and Time | Configure time, date, time zone, and clocks for different time zones |
| | region and Language Options | Configure the format for date, time, currency, and so on that are region-specific options; also used to customize keyboard settings |
| Additional Options | | Holds special Control Panel utilities that are system specific, such as an NVIDIA video display or Java Control Panel |

**Windows Registry:**
- Registry
  - A central Windows database file that holds hardware and software configuration information
- User profile
  - All settings associated with a specific user, including desktop settings, network configurations, and applications that the user has access to; it is part of the registry

**Table: Windows registry subtrees**

| **Registry subtree** | **Subtree function** |
| -------------------- | -------------------- |
| Hkey_Local_Machine | Holds global hardware configuration. Included in the branch is a list of hardware components installed in the computer, the software drivers that handle each component, and the settings for each device. This information is not user specific.  |
| Hkey_Users | Keeps track of individual users and their preferences |
| Hkey_Current_User | Holds a specific user's configuration, such as software settings, how the desktop appears, and what folders the user has created |
| Hkey_Current_Config | Holds information about the hardware profile that is used when the computer first boots |
| Hkey_Classes_Root | Holds file associations and file links. The information held here is what allows the correct application to start when you double-click a filename in Windows Explorer/File Explorer or My Computer/Computer (provided that the file extension is registered) |