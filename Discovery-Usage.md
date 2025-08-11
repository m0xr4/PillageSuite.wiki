# Intro
This is the main menu to explore imported data. Use it to write and run Cypher queries, inspect results as a table or graph, drill into node details, and quickly locate items via live search.

<img width="650" height="280" alt="image" src="https://github.com/user-attachments/assets/04d2a9d9-f877-476c-855a-e4cec3de0fad" />

# Query Editor
The query editor allows you to write, run, abort, and save Cypher queries against your connected Neo4j database.

- **Syntax**: Cypher  
- **Actions**: Run, Abort, Save  

<img width="937" height="269" alt="image" src="https://github.com/user-attachments/assets/cdf7f5b1-96b6-4f4f-b6d0-1eb9670448d4" />

## Run Query
Executes the current Cypher query in the editor.  
The result is displayed as a table or graph depending on the returned data.  
- For graph output, return paths.  
- For table output, return properties such as `name`, `path`, etc.

## Abort Query
Displayed only while a query is running. Stops execution, useful for long-running queries you want to cancel.

## Save Query
Stores the current query for reuse. You can name it, rerun it later, and delete it as needed.  
Saved queries, along with all prebuilt queries, are stored in the corresponding folder in `%appdata%`.  
More info: <https://github.com/m0xr4/PillageSuite/wiki/Query-Management#storage-of-queries>

# Table Functionality
The table view allows interaction with query results in a familiar grid format.  
- Sort columns by clicking the header.  
- Click a cell to copy its value to the clipboard.

<img width="590" height="160" alt="image" src="https://github.com/user-attachments/assets/16fb0507-86cd-4187-a67e-13704b8b2ff2" />

### Export
Export tables for reporting and downstream analysis.  
- **CSV**: Click the CSV button (top-right of the table) to export.

# Graph Functionality
Explore results visually to understand relationships and context.

<img width="550" height="400" alt="image" src="https://github.com/user-attachments/assets/e490d1a3-df1a-47d6-aaae-3e15bd7d8124" />

### Node Details
Click a node to open its details panel.  
- **Content**: Labels, properties, and node-specific queries.  
- **Node Details Queries**: Executes a new query scoped to the selected node and displays results in the standard output area.

### Expand
Right-click a node to add related nodes/relationships around it to broaden context.  
- **Basic Expand**: When enabled, expand operations on files limit relationships to the most common ACLs.

### Full-Screen
Toggle a full-screen graph canvas for focused analysis.  
- **How**: Click the Full-screen control in the graph toolbar.  
- **Use case**: Presentations, screenshots, or deep exploration without UI distractions.

# Live Search
Instantly find nodes by their name.  
- **Scope**: Searches the `name` property of all nodes.  
- **Behavior**: Results filter as you type; clearing resets the view. Clicking a result centers that node in the graph.  
- **Tips**: Use distinctive substrings (e.g., partial hostnames, user IDs) for faster matches.

<img width="279" height="282" alt="image" src="https://github.com/user-attachments/assets/4e94269b-7e02-468f-b908-59a4181775e6" />
