1. Download the current `Subversion4MSAccess-x.xx.mda` from [the release page](https://github.com/x-ware-ltd/access-scc-addin/releases).
2. Rename downloaded file to `Subversion4MSAccess.mda`
3. Close all open instances of Access.
4. Create/Open a project in Access.
5. Go to Add-In Manager (Database Tools->Add-Ins->Add-In manager), click Add New, select downloaded file.
This will copy it into `%USERPROFILE%\AppData\Roaming\Microsoft\AddIns` (Typically `C:\Users\<username>\AppData\Roaming\Microsoft\AddIns`).
6. Make sure it is marked as available - there should be a cross in the available column, if not, click install.
7. Close the Add-In manager.
8. To run Add-In, select it from the menu (Database Tools->Add-Ins->Subversion for MS Access)
9. If you still have issues, make sure the file is not blocked by Windows, locate the file, right click and go to properties. If the option is available to "Unblock", then select it. Your addin should now work.

