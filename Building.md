### Building from source
To build from source, there must be a working copy already installed. Make sure to follow the installation guide before performing the following steps.

1. Check out a copy of the source from svn trunk.
0. Open Access
0. Go to New > Blank Desktop Database
0. Click the little folder icon next to File Name
2. Set file name `AccessSCC.mdb`(was `Subversion4MSAccess.mdb`) (2002-2003 format)
3. Use the Add-In to import objects from directory containing source
4. Remove '-svntmp' suffix from forms created incorrectly - a list of which is shown in the results.
5. This database can then be modified to change the Add-In
6. Uninstall current version of the Add-In from Tools->Add-Ins->Add-In Manager
7. Close database, change extension from .mdb to .mda so it is recognised as an Add-In.
8. Close any instances of Access.
9. Erase previous version from %USERPROFILE%\AppData\Roaming\Microsoft\AddIns.
10. Follow the installation guide with the new mda.

Note: Be sure to uninstall the Add-In from the Add-In manager before editing it directly.