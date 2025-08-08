# String Search
Scan a list of files for credential-like strings, with context lines and an HTML report. You can generate both the file path list and the string list from Neo4j or provide your own files.

<img width="1180" height="779" alt="image" src="https://github.com/user-attachments/assets/094b6c61-8354-4fc9-a0a2-0de493553240" />


## Create Strings File
Build a search list from directory users plus common keywords.


<img width="731" height="220" alt="image" src="https://github.com/user-attachments/assets/b0736cf7-a949-4834-80d2-4c387c252ce2" />

* How: Click Create String List.
* Source: Runs a Cypher query for User.sam_account_name (editable), plus built-in placeholders like passw, key, etc.
* Result: Writes .\\string_list_YYYYMMDD_HHMMSS.txt in the current working directory.
* Format: One string per line. Duplicates are removed.
* Query requirement: Return the column aliased as name (e.g., RETURN n.sam_account_name AS name).

## Create Paths File
Build a list of candidate files to search.

<img width="759" height="233" alt="image" src="https://github.com/user-attachments/assets/639f9fc8-e9c2-4cee-957c-9717eabf0fd1" />


* How: Click Create File List.
* Source: Runs a Cypher query for files (editable). Default targets text/script/config-like files under 5MB.
* Result: Writes .\\file_list_YYYYMMDD_HHMMSS.txt in the current working directory.
* Format: One absolute path per line.
* Query requirement: Return the column aliased as path (e.g., RETURN n.full_path AS path).

## Executing Search
Run the scan across your file and string lists.

<img width="702" height="494" alt="image" src="https://github.com/user-attachments/assets/bfea33a3-9cfd-4788-92cf-a7d5c7fbc517" />


* Inputs: Select your File list and String list. Optional: enable Debug Mode for verbose logs.
* Run: Click Run Credential Gathering. Use Abort Gathering to stop; a partial report is still generated.

**Behavior:**
* Substring match, **NOT**-case-sensitive.
* Includes one line of context before and after each hit.
* Progress and logs stream live in the UI.

## Report Output
An HTML report summarizes results with highlighted hits and context.

<img width="1111" height="887" alt="image" src="https://github.com/user-attachments/assets/d4af4892-db21-40e8-ade6-498323849346" />


* File: search_results_YYYYMMDD_HHMMSS.html in the current working directory.
* Summary: Total files processed, files with hits, search strings, timestamp.
* Details: Collapsible section per file; line numbers; before/hit/after with highlighting.

**End states:**
* Success with hits: report written; path returned to UI.
* Aborted: partial report written.
* No hits: completes successfully with no report file.

## Considerations

* Input file hygiene: One entry per line; avoid empty lines. Paths must be readable by the app.
* Scope control: Tune your Cypher when generating lists (extensions, size limits) to keep scans fast and relevant.
* Large files: Each file is read line-by-line into memory for highlighting context; very large/binary files may reduce performance or produce noisy matches.
* Abort behavior: Aborting still writes a partial HTML report with completed files and hits so far. The Search will be Aborted after the current file finishes
