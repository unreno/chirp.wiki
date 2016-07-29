### SSIS Import Birth Data v1.0


Description of notable modifications to tasks in creation of package.


#### Connection Managers

TSV Birth Data
*	Properties
	*	Expressions
		*	ConnectionString: @[User::filename]

RESEARCHSQL.chirp
*	Server name: RESEARCHSQL
*	Database name: chirp


#### Variables

Name        | Scope   | Data Type | Value
----------- | ------- | --------- | -----
filename    | Package | String    | Some initial value
archive_dir | Package | String    | C:\Users\gwendt\Desktop\Data\NSBR\archive\

Set filename's value to something otherwise the package will fail validation.


#### Control Flow

Foreach Loop
*	Edit ...
	*	Collection
		*	Folder: C:\Users\gwendt\Desktop\Data\NSBR
		*	Files: *.tsv
		*	Retrieve file name: Fully qualified
	*	Variable Mappings
		*	Variable: User::filename
		*	Index: 0
*	Data Flow Task
	*	Edit ...
		*	Flat File Source
		*	OLE DB Destination
			*	Name of the table or view: vital:births_buffer
*	File System Task
	*	Edit ...
		*	General
			*	IsDestinationPathVariable: True
			*	DestinationVariable: User::archive_dir
			*	Operation: Move file
			*	IsSourcePathVariable: True
			*	SourceVariable: User::filename




#### Future Additions ( this is an old version, so none really )

Error handling

SFTP File Acquisition

Reseed ident

Set source_filename default value

Move from births_buffer to births

