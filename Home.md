# Quickstart - How to start using Pillage Suite

## 1. Get Data from Active Directory
The recommended first step is to gather Active Directory (AD) data. If you have not already done so, either compile the application from source after cloning the repository, or download one of the precompiled releases from:  
<https://github.com/m0xr4/PillageSuite/releases>  

Once installed, navigate to **Active Index** → **Domain Enumeration** and configure the required inputs.  
If the program is running on a domain-joined device, you may omit credentials for an LDAP search; in this case, the current Kerberos context will be used for authentication. 
<img width="610" height="482" alt="image" src="https://github.com/user-attachments/assets/3c2df0e5-fe4e-4594-8ca2-0b78efa31346" />

<img width="438" height="374" alt="image" src="https://github.com/user-attachments/assets/d569fd66-9614-4716-b747-f60b3d55cb14" />



For more information on the Active Index functionality, see:  
<https://github.com/m0xr4/PillageSuite/wiki/Data-Collection>


### 1.1 Get List of Computers / Servers
If you haven’t already, now is the time to set up your Neo4j instance. A ready-to-use Docker Compose configuration is available here:  
<https://github.com/m0xr4/PillageSuite/wiki/Data-Imports#neo4j-backend>  

Once the instance is running, connect to it using the **Connection** module.  

<img width="743" height="313" alt="image" src="https://github.com/user-attachments/assets/b162998d-9088-41aa-8f21-9a711a7249a3" />  

To import the generated ZIP file, navigate to **Import**. Select the appropriate import mode, choose the ZIP file, and click **Import Data**.  

<img width="234" height="332" alt="image" src="https://github.com/user-attachments/assets/ecde1c37-9d67-4f79-b095-fdeb5baae4bd" />  

With all domain information imported, we can run our first query. Navigate to the **Discovery** module.  

As an example, we can query for the DNS names of all computers in the domain. Optionally, the query can be filtered to return only computers where the operating system contains the string `"Server"`.  

**Example Queries:**  

`MATCH (c:Computer) RETURN c.dns_hostname`  

`MATCH (c:Computer WHERE c.operating_system CONTAINS "Server") RETURN c.dns_hostname`  

<img width="487" height="292" alt="image" src="https://github.com/user-attachments/assets/87dbc0c8-e9d6-4a06-95a2-8a3a7ac03176" />  

Click the **CSV** button to download the current output as a CSV file. This file will serve as the input for the next step, where we enumerate and index available shares in the domain.  

_NOTE: The CSV output generated this way includes a header row and quotes around the results. Both should be removed before using the file in the next step._  


## 2. - Enumerate and Index Shares
With a list of computers/servers, we are ready to start enumerating and indexing shares in the domain. You can either first run a standalone enumeration to only get available shares 

## 3. - Start Exploring

## 4. - Search for Credentials