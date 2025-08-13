# String Search
This module allows to search a list of files for strings in them. This can be used to search for passwords/keys etc. Since we have a detailed index of all accessible files imported in our db, we can easily create a target list. The module will generate a HTML report, highlighting the hits with context lines (one line before/after the hit). 

You can generate both the file path list and the string list from Neo4j or provide your own files.

<img width="1180" height="779" alt="image" src="https://github.com/user-attachments/assets/094b6c61-8354-4fc9-a0a2-0de493553240" />


## Create Strings File
This button generates a text file containing search patterns.
By default, it enumerates all usernames from the imported Active Directory (AD) dataset and appends a set of predefined keywords, producing a comprehensive search list.

Including all usernames can be an effective detection strategy. In numerous pentests, we have identified scripts with hardcoded credentials. While passwords are sometimes stored in variables or obfuscated in ways that make direct matching difficult, associated usernames typically remain in plain text. This makes username matching a reliable entry point for locating potential credential exposure in scripts or configuration files.

If a full enumeration is not required, the generated list can be customized. For example, you may restrict it to usernames belonging to high-privilege security groups (e.g., Domain Admins, Enterprise Admins) to reduce noise and focus on high-risk accounts.


<img width="731" height="220" alt="image" src="https://github.com/user-attachments/assets/b0736cf7-a949-4834-80d2-4c387c252ce2" />

**Result:** Writes .\\string_list_YYYYMMDD_HHMMSS.txt in the current working directory.

**Format:** One string per line. Duplicates are removed.

**Query requirement:** Return the column aliased as name (e.g., RETURN n.sam_account_name AS name).

## Create Paths File
This button creates a list of files that may potentially contain credentials.
When executed, it runs a built-in query that returns all files matching the specified file extension. As with the strings file, you can modify this query to target additional file types, filter by filename patterns, or apply other criteria.

By default, the query excludes files larger than 15 MB. This limitation is intentional—since each file will be scanned line by line, restricting file size helps reduce processing time and resource usage. Consider adjusting the size limit to match your environment and performance requirements.

<img width="902" height="273" alt="image" src="https://github.com/user-attachments/assets/dee9b496-34a5-4cdc-81b5-9a98c73f1ecb" />

**Result:** Writes .\\file_list_YYYYMMDD_HHMMSS.txt in the current working directory.

**Format:** One absolute path per line.

**Query requirement:** Return the column aliased as path (e.g., RETURN n.full_path AS path).

## Executing Search
Once you have generated both the file list and the search string list, you can initiate the search process.
During execution, log output is streamed in real time to the Output field. When the search completes, an HTML report is generated in the current working directory.

If you abort the search, the application will still produce a partial HTML report containing results collected up to that point. The Abort button is available only after the search has started. When clicked, it stops the operation after the current file has finished processing, ensuring that results from that file are included in the report.

<img width="702" height="494" alt="image" src="https://github.com/user-attachments/assets/bfea33a3-9cfd-4788-92cf-a7d5c7fbc517" />


**Behavior:** Substring match, **NOT**-case-sensitive.

## Report Output
An HTML report summarizes results with highlighted hits and context.

<img width="1111" height="887" alt="image" src="https://github.com/user-attachments/assets/d4af4892-db21-40e8-ade6-498323849346" />


**Behavior:** Collapsible section per file

## Considerations

* **Note:** If you navigate away from the current menu, the current input state will be lost. The search process will continue to run in the background, and new output will appear if you return to the menu. This is a known issue and will be addressed in a future release.
* Input file hygiene: One entry per line; avoid empty lines. Paths must be readable by the app.
* Scope control: Tune your Cypher when generating lists (extensions, size limits) to keep scans fast and relevant.
* Large files: Each file is read line-by-line into memory for highlighting context; very large/binary files may reduce performance or produce noisy matches.
* Abort behavior: Aborting still writes a partial HTML report with completed files and hits so far. The Search will be Aborted after the current file finishes
