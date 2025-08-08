# Intro
To explore data we first need to enumerate and index metadata from shares and AD. The tool comes with bundled actions to enumerate and import data. In situations where you cannot or dont want to run the enumeration directly from the GUI you are free to use standalone (prebuilt or self developed) enumeration tools.


# Bundled Collection Methods
The tool allows to enumerate shares and the AD through its "Active Index" menu.

**Note:** The modules for enumerating Shares and indexing files use the current user context for authentication. If you want to use a specific user for the task, start Pillage Suite from a process (e.g. PowerShell) which was started with "runas /netonly".
``` 
runas /user:domain.local\username /netonly powershell
#In the newly opened powershell Window:
.\PillageSuite.exe 
```

<img width="1158" height="903" alt="active_index" src="https://github.com/user-attachments/assets/f8bdddf2-4f1b-43df-8477-9e6ed3c0f5eb" />


## Enumerate Active Directory
This module allows to connect to LDAP/S on DCs to collect all Users, Groups and Computers form the Domain. Username/Password or current Kerberos context can be used for authentication. This enumeration allows to correctly map nested permissions on shares and enable a complete picture. The tool will create a .ZIP file with the enumerated output. The module supports paged results and DCs using LDAP Signing.

## Enumerate Shares
This module allows to enumerate shares on a given list of hostnames. The output is saved in a .TXT file and can be used as input for the "Index Shares from list" module.

## Enumerate and index Shares
This module is basically a combination. Hostnames given as input are first enumerated for existing shares, the shares itself are then automatically indexed, using the options like max-depth (recursion) specified by the user. The output is written to a .JSONL file as the enumeration runs, so we don't run into memory limitations and get results even if the indexing gets somehow aborted.

**Currently the following metadata are enumerated for each share, directory and file:**
* Name
* Extension
* Full Path (UNC)
* Size (Bytes)
* Creation date
* Last modify date
* ACLs

## Index Shares from list
As the name suggests, this module will index Shares from a predefined list of Shares.

# Standalone Collection Methods
The bundled application uses rust components to conduct the enumerations. These components where first built as standalone tools and are available here:


# Build your own Collector
If you would like to create your own enumeration tool, you're free to do so, just make sure the output is compliant with the expected formats.