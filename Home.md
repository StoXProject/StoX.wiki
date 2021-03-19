Installation of StoX


# Windows - Alternative 1
1. Download the installer (zip file). Extract it to a Windows msi file (Installer created by Github Actions for StoX). Open the folder where the msi file is in File Explorer.
2. If you are in an institute with restrictions to run msi file, in File Explorer, choose (at the top menu of File Explorer) the File menu->Open Windows Powershell->Open Windows Powershell as administrator. Enter the admin password.
3. Now write this: msiexec /i [msifile]  
   Where [msifile] is the filename of the msifile without path  
   Example  
   msiexec /i StoX-3.0.1+dev.ceb31e6.msi
4. Press enter. Now msi installer starts.

***

# Windows - Alternative 2
1. Download the installer (zip file). Extract it to a Windows msi file (Installer created by Github Actions for StoX). Open the folder where the msi file is in File Explorer.
2. If the msi file is blocked (since it comes from another computer), rightclick it, choose properties and choose unblock.
3. If you are in an institute with restrictions to run msi file, rightclick the msi file and Press 'Run As Administrator'. 

Note: In Windows, the menu choice 'Run as Administrator' for msi files is not activated nor visible by default and must be activated (if not activated before) by using the following procedure:  
4) Create a text file (choose a path and name you want for it) i.e. 'C:\Temp\RunAsAdministrator.reg' and paste the following into the file:

> `Windows Registry Editor Version 5.00`  
> `[HKEY_CLASSES_ROOT\Msi.Package\shell\runas]`  
> `@="Run as &Administrator"`  
> `[HKEY_CLASSES_ROOT\Msi.Package\shell\runas\command]`  
> `@="msiexec /i \"%1\""`  

5) Open regedit in Admin mode by writing 'regedit' on startmenu and rightclicking the regedit and choose 'Run As Administrator'. Enter the admin password. Now you are able to modify keys and values in registry.
6) Choose File->Import and select the file RunAsAdminstrator.reg. The keys and values for the choice 'Run As Administrator' will be added to the registry. Close regedit.
7) Now you able to see the 'Run As Administrator' choice at the msi file when rightclicking.


Good luck.