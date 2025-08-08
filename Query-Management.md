# Predefined Queries

Curated Cypher snippets shipped with the app.
* Purpose: Quick-start discovery tasks (files, shares, ACLs, etc.).
* Access: Discovery → Saved Queries → Predefined.
* Behavior: Read-only. You can run them but not edit or delete.

# User defined Queries

Your personal saved Cypher snippets.
* Create: Write a query in the editor → Save → provide a name.
* Manage: Discovery → Saved Queries → Your Saved Queries.
* Actions: Run: Executes the stored Cypher. / Delete: Removes it from your list.
* Scope: Persist across app restarts per user profile.

# Identity based Queries used for Node Details
Predefined, context-aware queries for Identity nodes.
* Access: Select a node of type Identity → Node Details → Predefined Queries.
* Parameterization: Uses $nodeSID, which is auto-replaced with the selected node’s sid before execution.
* Usage: Click to run; results appear like any other query output.

# Storage of Queries
User and predefined entries are stored in a single JSON file.
* File name: saved_queries.json
* Location: `%APPDATA%\com.pillagesuite.app\saved_queries.json`
* Backup: Close the app, copy saved_queries.json to your backup location.
* Transfer: Place saved_queries.json into the same directory on the target machine/user profile.

**Notes:** If the file is missing, the app recreates it with defaults on next launch

<img width="293" height="754" alt="image" src="https://github.com/user-attachments/assets/f33e4382-8fa5-43d3-bfc1-a3aaf8a8d75e" />
