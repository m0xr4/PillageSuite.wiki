# Intro
To begin querying your indexed data, it must first be imported into the database. A ready-to-use Docker configuration for hosting a Neo4j instance is provided below.  
On Windows, it is recommended to use WSL to host the Docker container.  

Once the database is accessible, connect to it using the **Connection** menu.  
For importing data, use the **Import** submenu and the corresponding import modes to load generated outputs from the enumeration phase.  

<img width="600" height="375" alt="import" src="https://github.com/user-attachments/assets/fa0deda0-d580-4e88-a4bd-906f64e69cac" />

# Neo4j Backend
Neo4j is used as the database to store all enumerated data.  
Below is a Docker Compose configuration to quickly spin up a Neo4j database. Using Docker inside WSL is recommended.  

If you do not use this configuration, ensure that your Neo4j instance has the **APOC** plugin installed.  
The username and password for database access are set via:  
`NEO4J_AUTH=<username>/<your_password>`

~~~yaml
version: "3.8"

services:
  neo4j-apoc:
    image: neo4j:2025.02.0
    container_name: neo4j-apoc
    ports:
      - "7474:7474"
      - "7687:7687"
    environment:
      - NEO4J_apoc_export_file_enabled=true
      - NEO4J_apoc_import_file_enabled=true
      - NEO4J_apoc_import_file_use__neo4j__config=true
      - NEO4J_PLUGINS=["apoc"]
      - NEO4J_AUTH=neo4j/your_password
      # Set initial heap and maximum heap
      - NEO4J_server_memory_heap_initial__size=4G
      - NEO4J_server_memory_heap_max__size=4G
      - NEO4J_dbms_memory_transaction_total_max=4G
~~~

# Import Active Directory Data
The **Import Domain Info** mode accepts the generated `.ZIP` file from the corresponding **Active Index** module.

# Import ShareIndex
The **Import SharesIndex** mode accepts the generated `.JSONL` file from the corresponding **Active Index** module.

# Create Built-in Identities
The **Create Builtin Identities** button is primarily useful when domain information is not indexed and you want to resolve built-in SIDs to their display names  
(e.g., `S-1-5-32-544` → `BUILTIN\Administrators`).  

If domain information is imported, this step is unnecessary, as it is already handled during the import process.
