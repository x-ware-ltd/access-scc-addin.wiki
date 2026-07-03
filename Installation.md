1. Download the current `AccessSCC.mda` from [the release page](https://github.com/x-ware-ltd/access-scc-addin/releases).
1. Close all open instances of Access.
1. Create/Open a project in Access.
1. Go to Add-In Manager (Database Tools->Add-Ins->Add-In manager), click Add New, select downloaded file.
This will copy it into `%USERPROFILE%\AppData\Roaming\Microsoft\AddIns` (Typically `C:\Users\<username>\AppData\Roaming\Microsoft\AddIns`).
1. Make sure it is marked as available - there should be a cross in the available column, if not, click install.
1. Close the Add-In manager.
1. To run Add-In, select it from the menu (Database Tools->Add-Ins->Access SCC)
1. If you still have issues, make sure the file is not blocked by Windows, locate the file, right click and go to properties. If the option is available to "Unblock", then select it. Your addin should now work.

