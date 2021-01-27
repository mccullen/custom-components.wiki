# JdbcOntologyWriter
Default behavior will create the table if it doesn't exist. Otherwise, it will assume the correct schema and attempt to insert into it.
## Configuration Parameters
### DriverClassName
- **Description**: 
- **Mandatory**: 
### URL
- **Description**: 
- **Mandatory**: 
### Username
- **Description**: 
- **Mandatory**: 
### Password
- **Description**: 
- **Mandatory**: 
### Table
- **Description**: The FULL name of the table you want to write to. For example My_Databalse.My_Schema.My_Table. 
- **Mandatory**: True
### CreateTableSuffix
- **Description**: Any additional lines you want to add to the end of the CREATE TABLE statement. This may be useful for adding an autoincrementing identity column. See the example below. 
- **Mandatory**: False
### DocumentIdColAndDatatype
- **Description**: 
- **Mandatory**: 
### KeepAll
- **Description**: 
- **Mandatory**: 