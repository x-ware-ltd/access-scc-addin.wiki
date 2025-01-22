To build from source, there must be a copy of the AddIn already installed. Make sure to follow the installation guide before performing the following steps.


### Building from source

1. Check out a copy of the source from GitHub
0. Open Access
0. Go to New > Blank Desktop Database
0. Click the little folder icon next to File Name
2. Set file name `AccessSCC.mdb`(was `Subversion4MSAccess.mdb`) (**Ensure you select 2002-2003 format from the dropdown**)
3. Use the Add-In to import objects from directory containing source
4. Remove '-svntmp' suffix from forms created incorrectly - a list of which is shown in the results.
5. This database can then be modified to change the Add-In
6. Uninstall current version of the Add-In from Tools->Add-Ins->Add-In Manager
7. Close database, change extension from .mdb to .mda so it is recognised as an Add-In.
8. Close any instances of Access.
9. Erase previous version from %USERPROFILE%\AppData\Roaming\Microsoft\AddIns.
10. Follow the installation guide with the new mda.

Note: Be sure to uninstall the Add-In from the Add-In manager before editing it directly.

### Building using `accessc`
N.b. accessc is only available for employees of X-Ware Ltd currently.
You need the latest version of `accessc`, this is currently only available by checking out master, then substituting this for the command below, run from the accessc checkout folder: `poetry run accessc build ..\access-scc-addin\ --clean`.

1. Check out a copy of the source from GitHub
0. Add a file into the repository called `MSAccessProject.config`, with the following contents:
```
    [accessc]
    database_name = AccessSCC
    database_version = 2002/2003
```
3. Open a CMD/Powershell/Terminal to this folder and run `accessc build --clean`
0. Once the AddIn is built, you will get the build location shown
0. Change extension of this database to `AccessSCC.mda` so it is recognised as an Add-In.
0. Close any instances of Access.
0. Erase previous version from %USERPROFILE%\AppData\Roaming\Microsoft\AddIns.
0. Follow the installation guide with the new mda.

Note: Be sure to uninstall the Add-In from the Add-In manager before editing it directly.