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

<img width="550" height="450" alt="active_index" src="https://github.com/user-attachments/assets/f8bdddf2-4f1b-43df-8477-9e6ed3c0f5eb" />


## Enumerate Active Directory
This module allows to connect to LDAP/S on DCs to collect all Users, Groups and Computers form the Domain. Username/Password or current Kerberos context can be used for authentication. This enumeration allows to correctly map nested permissions on shares and enable a complete picture. The tool will create a .ZIP file with the enumerated output. The module supports paged results and DCs using LDAP Signing.

<img width="610" height="482" alt="image" src="https://github.com/user-attachments/assets/3c2df0e5-fe4e-4594-8ca2-0b78efa31346" />

## Enumerate Shares
This module allows to enumerate shares on a given list of hostnames. The output is saved in a .TXT file and can be used as input for the "**Index Shares from list**" module.

## Enumerate and index Shares
This module is basically a combination. Hostnames given as input are first enumerated for existing shares, the shares itself are then automatically indexed, using the options like max-depth (recursion) specified by the user. The output is written to a .JSONL file as the enumeration runs, so we don't run into memory limitations and get results even if the indexing gets somehow aborted.

<img width="550" height="560" alt="image" src="https://github.com/user-attachments/assets/0a6120de-c07f-440b-892c-9194c5ff8c5e" />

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
The bundled application uses rust components to conduct the enumerations. These components where first built as standalone tools and are available here: [Pillage Suite Collectors](https://github.com/m0xr4/PillageSuite-Collectors)


# Build your own Collector
If you would like to create your own enumeration tool, you're free to do so, just make sure the output is compliant with the expected formats.

## JSONL basics
* Format: One JSON object per line (UTF‑8), no arrays.
* **Packaging**: Either feed .jsonl directly, or for domain imports provide a .zip with specific filenames (below).
* Timestamps: Prefer RFC3339/ISO-8601 strings for values later parsed via datetime() in Neo4j.

## Domain/LDAP JSONL schemas
These power the “domain” and individual “users/groups/computers” imports.

Domain ZIP package (combined)

* Contents: three JSONL files, any names beginning with:
* * computers_*.jsonl
* * users_*.jsonl
* * groups_*.jsonl
* Each line in each of the files must conform to the schemas below

### Users (one JSON object per line)
Example: 

`{"distinguished_name":"CN=Alice,OU=Users,DC=example,DC=com","cn":"Alice","sam_account_name":"alice","sid":"S-1-5-21-...-1101","when_created":"2021-05-14T10:22:00Z","last_logon":"2024-01-02T09:01:00Z"}`

### Groups (one JSON object per line)
Example: 

`{"distinguished_name":"CN=Domain Admins,CN=Users,DC=example,DC=com","cn":"Domain Admins","sid":"S-1-5-32-544","members":["CN=Alice,OU=Users,DC=example,DC=com","CN=Bob,OU=Users,DC=example,DC=com"]}`

### Computers (one JSON object per line)
Example:

`{"distinguished_name":"CN=PC01,OU=Computers,DC=example,DC=com","cn":"PC01","dns_hostname":"pc01.example.com","operating_system":"Windows 11","os_version":"10.0.26100","when_created":"2023-09-01T11:30:00Z","last_logon":"2024-01-02T12:00:00Z"}`

# Share/Filesystem NDJSON schema
For file/share indexing data, produce NDJSON (one JSON object per line) with metadata and ACLs.
* Entry (file/directory/share)
* Required: name (string), full_path (string), entry_type ("file"|"directory"|"share"), size (number), extension (string), created (string), modified (string), acls (array of ACE)
* ACE object
* * Required: identity (SID string, e.g., "S-1-5-21-..."), permissions (array of strings)
* * Permission names: Use the same strings expected by built-in queries, e.g. "FullControl", "Modify", "ReadAndExecute", "ReadAndWrite", "Read", "Write", "GenericRead", "GenericWrite", "WriteData/AddFile", "ReadData/ListDirectory", etc.

Example:

`{"name":"secrets.txt","full_path":"\\\\FS01\\Share\\secrets.txt","size":1234,"extension":"txt","created":"2024-06-01 10:00:00 UTC","modified":"2024-06-01 11:00:00 UTC","entry_type":"file","acls":[{"identity":"S-1-5-21-...-1101","ace_type":"ALLOWED","access_mask":2032127,"permissions":["FullControl"]},{"identity":"S-1-5-32-545","ace_type":"ALLOWED","access_mask":1179817,"permissions":["Read","ReadAndExecute"]}]}`