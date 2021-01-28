# JdbcOntologyWriter
Default behavior will create the table if it doesn't exist. Otherwise, it will assume the correct schema and attempt to insert into it.
## Configuration Parameters
### DriverClassName
- **Description**: The full class name of the jdbc driver. Make sure that the driver is on the java CLASSPATH (I usually put it in CTAKES_HOME/lib)
- **Mandatory**: True
### URL
- **Description**: The UTF-8 encoded url to use to hook up the jdbc driver specified by DriverClassName. Using an encoded url is useful if, for example, your url needs to contain equal to (=) signs. Since the equal to character is not allowed in configuration parameter values (it is a key character reserved for specifying parameter=value pairs), you can use %3D instead.
- **Mandatory**: True
### Username
- **Description**: 
- **Mandatory**: False
### Password
- **Description**: 
- **Mandatory**: False
### Table
- **Description**: The FULL name of the table you want to write to. For example My_Databalse.My_Schema.My_Table. 
- **Mandatory**: True
### CreateTableSuffix
- **Description**: Any additional lines you want to add to the end of the CREATE TABLE statement. This may be useful for adding an autoincrementing identity column. See the example below. 
- **Mandatory**: False
### DocumentIdColAndDatatype
- **Description**: 
- **Mandatory**: False
### KeepAll
- **Description**: 
- **Mandatory**: False