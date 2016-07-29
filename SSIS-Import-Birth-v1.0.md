### SSIS Import Birth Data v1.0


Description of notable modifications to tasks in creation of package.


#### Connection Managers

TSV Birth Data
*	Properties
	*	ConnectionString: BLANK (SSIS will repopulate it)
	*	Expressions
		*	ConnectionString: @[User::filename]

RESEARCHSQL.chirp
*	Server name: RESEARCHSQL
*	Database name: chirp


#### Variables

Name        | Scope   | Data Type | Value
----------- | ------- | --------- | -----
source_dir  | Package | String    | C:\Users\gwendt\Desktop\Data\NSBR\
archive_dir | Package | String    | C:\Users\gwendt\Desktop\Data\NSBR\archive\
filename    | Package | String    | Some initial value
fileandpath | Package | String    | 

fileandpath 
*	Properties
	*	EvaluateAsExpresssion: True
	*	Expression: @[User::source_dir] + @[User::filename]


Set filename's value to something otherwise the package will fail validation.


#### Control Flow

Foreach Loop
*	Edit ...
	*	Collection
		*	Folder: C:\Users\gwendt\Desktop\Data\NSBR\
		*	Files: *.tsv
		*	Retrieve file name: Name and extension
	*	Variable Mappings
		*	Variable: User::filename
		*	Index: 0
*	Execute SQL Task
	*	SQL Statement: DBCC CHECKIDENT( 'vital.births_buffer', RESEED, 0);
*	Data Flow Task
	*	Edit ...
		*	Flat File Source
		*	Derived Column
			*	Edit ...
				*	Derived Column Name: source_filename
				*	Expression: @[User::filename]
			*	Show Advanced Editor ...
				*	Input and Output Properties
					*	Derived Column Output -> Output Columns -> source_filename
						*	DataType: string [DT_STR]
						*	Length: 255
		*	OLE DB Destination
			*	Name of the table or view: vital:births_buffer
*	File System Task
	*	Edit ...
		*	General
			*	IsDestinationPathVariable: True
			*	DestinationVariable: User::archive_dir
			*	Operation: Move file
			*	IsSourcePathVariable: True
			*	SourceVariable: User::filewithpath




#### Future Additions ( this is an old version, so none really )

Error handling

SFTP File Acquisition

Move from births_buffer to births





