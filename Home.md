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
With a list of computers/servers, we can begin enumerating and indexing shares in the domain. You can choose to either run a standalone share enumeration (to list only available shares) or perform enumeration and indexing simultaneously.
  
<img width="550" height="560" alt="image" src="https://github.com/user-attachments/assets/0a6120de-c07f-440b-892c-9194c5ff8c5e" />


A **standalone share enumeration** will return all shares from the queried systems, regardless of whether the current user has access.  
When running **standalone indexing** or **combined enumeration + indexing**, the output will be a `.jsonl` file containing metadata. Unlike the standalone enumeration, the `.jsonl` from an indexing operation will include **only** the shares the current user has access to. 

**Note:** Enumeration is performed using the current user context.  
If your testing system is not logged in with a domain user from the target domain, start Pillage Suite under a `runas` context with the appropriate credentials.  
For more details, see:  
<https://github.com/m0xr4/PillageSuite/wiki/Data-Collection#bundled-collection-methods>  



### 2.1 Import Share Data
With the indexing operation complete, you will have a `.jsonl` file containing all collected metadata ready for import.  
Navigate to the **Import** module, select the appropriate import mode, and click **Import Data**.  

**Note:** Keep the checkbox next to *Initial Import* selected.  
Only uncheck it if you are later enumerating shares with another user and wish to import additional data.  
When *Initial Import* is unchecked, a different query is used to ensure that only files/folders not previously imported are added to the database.  
Due to this lookup process, a non-initial import will be slower.  

<img src="https://github.com/user-attachments/assets/7c2af9ab-79e2-4595-9945-0518304ea97a" width="250" height="450" />


## 3. Start Exploring the Data
Congratulations! if you made it this far you are now ready to explore the data from your shares. 

### 3.1 Stats
A first impression can be seen on the **Stats** page:  

<img width="850" height="550" alt="image" src="https://github.com/user-attachments/assets/a8126cc5-6343-4f29-a6ec-d15dfa85f2f8" />

### 3.2 Discovery
The **Discovery** menu is where you can run both built-in and custom queries. Output can be viewed in either a **table view** or a **graph view**.

The graph view includes a **node details** pane, which displays the properties of the currently selected node. For identity nodes, additional context-specific queries are available, starting from the selected node. 

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/c03228dc-6fa6-46c1-9e49-46c959694be8" />



By right-clicking any node in the graph, you can choose **Expand** to view related context:  
- On non-identity nodes, this shows which identities have access to the selected directory, file, or share.  
- On identity nodes, this shows where the current user is a member or which identities are members of the selected group. 

<img width="550" height="400" alt="image" src="https://github.com/user-attachments/assets/e490d1a3-df1a-47d6-aaae-3e15bd7d8124" />

<img width="550" height="400" alt="image" src="https://github.com/user-attachments/assets/0c8f0cfd-15d9-42ad-83a3-dc9f8f20323e" />


 

The **Live Index Search** allows you to quickly search the entire database for nodes by name. Selecting a result will load the corresponding node in the graph for further exploration.

<img width="399" height="324" alt="image" src="https://github.com/user-attachments/assets/bf2b43f2-1f27-4ad1-8be1-f08dedb6b193" />
  

Most built-in queries output data in **table view**. Tables can be sorted and exported as CSV files. Clicking a cell in the table copies its value to the clipboard.

<img width="850" height="395" alt="image" src="https://github.com/user-attachments/assets/01423176-7b91-4c01-a1d3-e16ce6c80d7c" />


## 4. - Search for Credentials
In addition to identifying exposed data through misconfigured permissions, Pillage Suite allows you to search a list of files for specified strings.  
This can be useful for locating common credential patterns or other data of interest.  
The operation is implemented in the **Credential Gathering** menu.  

Usage of this module is described here:  
<https://github.com/m0xr4/PillageSuite/wiki/Credential-Gathering>  
