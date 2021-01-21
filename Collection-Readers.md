## TeradataJdbcReader
### Configuration Parameters
#### SqlStatement
- **Description**: The SQL statement to retrieve the documents.
- **Mandatory**: True
#### DocTextColName
#### DriverClassName

### Example Piper File Line
<pre>
reader icapa.cr.TeradataJdbcReader SqlStatement="SELECT * FROM Db.Note;" DocTextColName=note DriverClassName="com.teradata.jdbc.TeraDriver" DocumentIdColumnName=Note_Id URL="jdbc:teradata://EDWP/CHARSET%3DUTF8,ENCRYPTDATA%3DON,TCP%3DKEEPALIVE,TMODE%3DANSI,LOGMECH%3DKRB5"
</pre>
