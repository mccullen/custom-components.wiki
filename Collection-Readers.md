## TeradataJdbcReader
### Configuration Parameters
#### SqlStatement
- **Description**: The SQL statement to retrieve the documents
- **Mandatory**: True
#### DocTextColName
- **Description**: The name of the column that contains the text you want to analyze
- **Mandatory**: True
#### DriverClassName
- **Description**: The full class name of the jdbc driver
- **Mandatory**: True
#### DocumentIdColumnName
- **Description**: The name of the column used to identify the document. This should be unique for each document.
- **Mandatory**: True
#### URL
- **Description**: The url to use to hook up the jdbc driver specified by DriverClassName
- **Mandatory**: True
#### Username
- **Description**: The username to use to log into the database. If not provided, the reader will attempt to connect using only the URL.
- **Mandatory**: False
#### Password
- **Description**: The password to use to log into the database. If not provided, the reader will attempt to connect using only the URL.
- **Mandatory**: False

### Example Piper File Line
<pre>
reader icapa.cr.TeradataJdbcReader SqlStatement="SELECT * FROM Db.Note;" DocTextColName=note DriverClassName="com.teradata.jdbc.TeraDriver" DocumentIdColumnName=Note_Id URL="jdbc:teradata://EDWP/CHARSET%3DUTF8,ENCRYPTDATA%3DON,TCP%3DKEEPALIVE,TMODE%3DANSI,LOGMECH%3DKRB5"
</pre>
