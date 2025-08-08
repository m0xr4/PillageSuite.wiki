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

# Import ShareIndex