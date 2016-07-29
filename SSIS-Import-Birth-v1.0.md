### SSIS Import Birth Data v1.0


#### Connection Manager

TSV Birth Data

RESEARCHSQL.chirp


#### Variables

Name        | Scope   | Data Type | Value
----------- | ------- | --------- | -----
filename    | Package | String    | Some initial value
archive_dir | Package | String    | C:\Users\gwendt\Desktop\Data\NSBR\archive\

Set filename's value to something otherwise the package will fail validation.


#### Control Flow

Foreach Loop
*	Collection
	* Folder: C:\Users\gwendt\Desktop\Data\NSBR
	* Files: *.*
	* Retrieve file name: Fully qualified
*	Variable Mappings
	* Variable: User::filename
	* Index: 0

Data Flow Task

File System Task


#### Data Flow


Flat File Source

OLE DB Destination



