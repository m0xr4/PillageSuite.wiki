# Intro
To actually start querying your indexed data, an import to the database is necessary. A ready to use docker configuration to host a neo4j instance is below. On windows, i recommend to use WSL to host the Docker container.
Once the db is accessible, you can connect to it using the **Connection** menu. For importing data, use the **Import** sub menu and corresponding import modes to import generated outputs from the enumeration phase.

<img width="1205" height="747" alt="import" src="https://github.com/user-attachments/assets/fa0deda0-d580-4e88-a4bd-906f64e69cac" />


# Neo4j Backend
Neo4j is used as a Database to hold all the enumerated data. below you can find a docker file to quickly spin up a neo4j Database. Usage of docker inside WSL is recommended.
If you do not use this configuration below, make sure your neo4j instance has the apoc plugin installed.
Username and password for the access is controlled with this line: ```NEO4J_AUTH=<username>/<your_password>```
```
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
```

# Import Active Directory Data
The import mode Import Domain Info accepts the generated .ZIP file from the corresponding Active Index module.

# Import ShareIndex
The import mode Import SharesIndex accepts the generated .JSONL file from the corresponding Active Index modules

# Create Builtin Identities
The Create Builtin Identities Button is primarily useful when you do not index Domain information and want to resolve some builtin SIDs to their Display name, e.g. S-1–5–32–544 -> BUILTIN\Administrators. If you import domain information, there is no need to run this, as its already handled.
