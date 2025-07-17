* **OLE Tools**

A package of python tools to analyze Microsoft OLE2 files ([Wikipedia](http://en.wikipedia.org/wiki/Compound_File_Binary_Format)).

Unzip docx and check it.

`https://github.com/decalage2/oletools`

* **Registry Explorer**

Load and browse registries (C\Windows\System32\config)

**HKEY_CURRENT_CONFIG** - Active hardware profile. Display, printers, device settings.

**HKEY_CURRENT_USER** - Current user config. Desktop, UI prefs, user apps.

**HKEY_LOCAL_MACHINE\SAM** - Local user accounts. Password hashes, group dat. Requires SYSTEM privileges or tools like reg save or Volume Shadow Copy to access. (mimikatz!).

**HKEY_LOCAL_MACHINE\Security** - LSA secrets. Service creds, audit policies.

**HKEY_LOCAL_MACHINE\Software** - Global app settings. Installed apps, drivers, licensing.

**HKEY_LOCAL_MACHINE\System** -  System boot & services. Services, drivers, control sets.

* **ShellBags**

Store information about user preferences and interactions with folders in the file system so if user opened any folders then it will be stores in ShellBag and that ShellBag is stored in UsrClass registry hive for each user.

`C:\Users\<UserName>\AppData\Local\Microsoft\Windows`

