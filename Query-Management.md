# Predefined Queries
These are queries shipped with Pillage Suite. They are accessible via the sidebar in the **Discovery** menu and serve as reference points for exploring your data (files, shares, ACLs, etc.).  

If you want to contribute, they are defined here:  
<https://github.com/m0xr4/PillageSuite/blob/main/src-tauri/src/saved_queries.rs>

<img width="750" height="460" alt="image" src="https://github.com/user-attachments/assets/ddfb9fae-b981-452f-83de-4662db99df0d" />

# User-Defined Queries
These are your personal saved Cypher snippets.  
To create a new one:  
1. Write a query in the editor.  
2. Click **Save**.  
3. Provide a name.  

You can run or delete your saved queries. They persist across app restarts.

# Identity-Based Queries for Node Details
These predefined, context-aware queries appear in the node details pane in the graph view for **Identity** nodes. 
<img width="460" height="400" alt="image" src="https://github.com/user-attachments/assets/81abe377-4328-4c4c-8d80-12e0a11b09f8" />
 

To change or extend them, you can either:  
- Edit the source here (requires recompiling the app):  
  <https://github.com/m0xr4/PillageSuite/blob/468128e52555466b525d557931aeccac185616ba/src-tauri/src/saved_queries.rs#L73>  
- Modify the generated `.json` file on disk (see **Storage of Queries** below).  

**Parameterization:** Uses `$nodeSID`, which is automatically replaced with the selected node’s SID before execution.

# Storage of Queries
User and predefined entries are stored together in a single JSON file on disk. This makes it easy to extend, save, or share your queries.

- **File name:** `saved_queries.json`  
- **Location:** `%APPDATA%\com.pillagesuite.app\saved_queries.json`  

**Notes:** If the file is missing, the app will recreate it with default queries on the next launch.



