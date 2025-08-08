# Intro
This is the main menu to explore the imported data. Use it to write and run Cypher queries, inspect results as a table or graph, drill into node details, and quickly locate items via live search.
<img width="1330" height="562" alt="image" src="https://github.com/user-attachments/assets/04d2a9d9-f877-476c-855a-e4cec3de0fad" />


# Query Editor
A small editor field which allows you to write, run, abort, and save Cypher queries against your connected Neo4j database.

- **Syntax**: Cypher
- **Actions**: Run, Abort, Save

<img width="937" height="269" alt="image" src="https://github.com/user-attachments/assets/cdf7f5b1-96b6-4f4f-b6d0-1eb9670448d4" />


## Run Query
Executes the current Cypher query.

- **How**: Click Run or use the keyboard shortcut (Ctrl/Cmd+Enter).
- **Result**: The Results area updates with a Table view OR Graph view (if the result contains nodes/relationships).

## Abort Query
Stops a running query (useful for long-running operations).

- **How**: Click Abort while the query is executing.

## Save Query
Stores the current query for reuse.

- **How**: Click Save, provide a name.
- **Where**: Access saved items from the Saved Queries menu.

## Output
After running a query, the Results area provides:

- **Table**: Tabular rows for quick sorting, copying, and exporting.
- **Graph**: Visual network of nodes and relationships (when applicable).
- **Messages**: Execution time, row counts, and any error details.

# Table functionality
Interact with query results in a familiar grid.

- **Sort & Inspect**: Click column headers to sort
- **Copy Value**: Copy the desired cell to copy its value.
<img width="909" height="196" alt="image" src="https://github.com/user-attachments/assets/1f808782-c49b-41cb-b168-9b436cdc90de" />


### Export
Export result data for reporting and downstream analysis.

- **CSV**: Export the current table to CSV by clicking on the CSV button top right of the table

# Graph functionality
Explore results visually to understand relationships and context.
<img width="1093" height="645" alt="image" src="https://github.com/user-attachments/assets/51524ea3-b3ed-4602-b27e-d9542543436c" />


### Node Details
Click a node to open its details panel.

- **What you see**: Labels, properties, and node specific Queries.
- **Node Details Queries**: Executes a new query scoped to the selected node and displays results in the standard output area.

### Expand
Use right click on a node to add related nodes/relationships around a selected node to broaden context.

#### Basic Expand
When this toggle is active, expand Operation on files will limit relationships to it to the most common ACLs.

### Full-screen
Toggle a full-screen graph canvas for focused analysis.

- **How**: Click the Full-screen control in the graph toolbar.
- **Use case**: Presentations, screenshots, or deep exploration without UI distractions.

# Live Search
Instantly find nodes by their name.

- **Scope**: Searches the name property of all nodes
- **Behavior**: Results narrow as you type; clearing resets the view. Clicking on a result will center this node in the graph.
- **Tips**: Use distinctive substrings (e.g., partial hostnames, user IDs) for faster matches.

<img width="279" height="282" alt="image" src="https://github.com/user-attachments/assets/4e94269b-7e02-468f-b908-59a4181775e6" />
