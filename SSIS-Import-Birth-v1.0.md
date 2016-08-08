### SSIS Import Birth Data v1.0


Description of notable modifications to tasks in creation of package.


#### Connection Managers

PSV Birth Data
*	Properties
	*	ConnectionString: BLANK (SSIS will repopulate it)
	*	Expressions
		*	ConnectionString: @[User::filename]
*	Columns
	*	Column Delimiter: Vertical Bar {|}

RESEARCHSQL.chirp
*	Server name: RESEARCHSQL
*	Database name: chirp


#### Variables

Name        | Scope   | Data Type | Value
----------- | ------- | --------- | -----
source_dir  | Package | String    | C:\Users\gwendt\Desktop\Data\NSBR\v1.0\
archive_dir | Package | String    | Some irrelevant initial value
filename    | Package | String    | Some irrelevant initial value
fileandpath | Package | String    | 

*	fileandpath 
	*	Properties
		*	EvaluateAsExpresssion: True
		*	Expression: @[User::source_dir] + @[User::filename]
*	archive_dir
	*	Properties
		*	EvaluateAsExpresssion: True
		*	Expression: @[User::source_dir] + "\\archive\\"


Set filename's value to something otherwise the package will fail validation.


#### Control Flow

Foreach Loop
*	Edit ...
	*	Collection
		*	Files: *.psv
		*	Retrieve file name: Name and extension
		*	Expressions:
			*	Directory: @[User::source_dir]
	*	Variable Mappings
		*	Variable: User::filename
		*	Index: 0
*	Execute SQL Task
	*	SQL Statement: EXEC bin.reset_vital_births_buffer_identity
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
			*	UseDirectoryIfExists: True
			*	Name: Create Archive
			*	Operation: Create Directory
			*	IsSourcePathVariable: True
			*	SourceVariable: User::archive_dir
*	File System Task
	*	Edit ...
		*	General
			*	Name: Archive File
			*	IsDestinationPathVariable: True
			*	DestinationVariable: User::archive_dir
			*	Operation: Move file
			*	IsSourcePathVariable: True
			*	SourceVariable: User::filewithpath




#### Future Additions ( this is an old version, so none really )

Error handling

SFTP File Acquisition

Move from births_buffer to births





