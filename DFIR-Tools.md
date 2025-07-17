* **OLE Tools**

A package of python tools to analyze Microsoft OLE2 files ([Wikipedia](http://en.wikipedia.org/wiki/Compound_File_Binary_Format)).

Unzip docx and check it.

`https://github.com/decalage2/oletools`

* **Registry Explorer**

Load and browse registries (C\Windows\System32\config)

**HKEY_CURRENT_CONFIG** - Display settings, printer configs, and device settings that may change between hardware profiles.

**HKEY_CURRENT_USER** - User environment variables, Mapped drives, Desktop settings, screen savers, Control Panel preferences, Installed applications’ user-specific settings

**HKEY_LOCAL_MACHINE\SAM** - User account credentials, password hashes, group membership for local users. Highly protected—requires SYSTEM privileges or tools like reg save or Volume Shadow Copy to access. (mimikatz)

**HKEY_LOCAL_MACHINE\Security** - Service account credentials, Domain cached credentials, Security policy configurations (e.g., audit policies, logon rights)

**HKEY_LOCAL_MACHINE\Software** - Installed applications, Drivers, Microsoft and third-party software, Licensing and activation

**HKEY_LOCAL_MACHINE\System** - Service definitions, driver configs, network settings