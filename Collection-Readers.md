# icapa.cr.JdbcReader
Reads in documents row by row from a SQL query. This should work with any SQL database that has a JDBC driver. Download the jar for the driver for your database and put in in CTAKES_HOME/lib and then specify the configuration parameters below to connect.
## Configuration Parameters
### SqlStatement
- **Description**: The SQL statement to retrieve the documents
- **Mandatory**: True
### DocTextColName
- **Description**: The name of the column that contains the text you want to analyze
- **Mandatory**: True
### DriverClassName
- **Description**: The full class name of the jdbc driver. Make sure that the driver is on the java CLASSPATH (I usually put it in CTAKES_HOME/lib)
- **Mandatory**: True
### DocumentIdColumnName
- **Description**: The name of the column used to identify the document. This should be unique for each document.
- **Mandatory**: True
### URL
- **Description**: The UTF-8 encoded url to use to hook up the jdbc driver specified by DriverClassName. Using an encoded url is useful if, for example, your url needs to contain equal to (=) signs. Since the equal to character is not allowed in configuration parameter values (it is a key character reserved for specifying parameter=value pairs), you can use %3D instead.
- **Mandatory**: True
### Username
- **Description**: The username to use to log into the database. If not provided, the reader will attempt to connect using only the URL.
- **Mandatory**: False
### Password
- **Description**: The password to use to log into the database. If not provided, the reader will attempt to connect using only the URL.
- **Mandatory**: False

## Example for Teradata Database
### Piper File
In this example, we use the [Default Clinical Pipeline](https://cwiki.apache.org/confluence/display/CTAKES/Default+Clinical+Pipeline#:~:text=The%20Default%20Clinical%20Pipeline%20produces,for%20negation%2C%20uncertainty%20and%20subject.) with our JdbcReader and write the output using the FileTreeXmiWriter that comes packaged with cTAKES.
<pre>
reader icapa.cr.JdbcReader SqlStatement="SELECT * FROM ICAPA.NLP_TBI_Note ORDER BY NLP_TBI_Note_Id;" DocTextColName=NOTE DriverClassName="com.teradata.jdbc.TeraDriver" DocumentIdColumnName=NLP_TBI_Note_Id URL="jdbc:teradata://EDWP/CHARSET%3DUTF8,ENCRYPTDATA%3DON,TCP%3DKEEPALIVE,TMODE%3DANSI,LOGMECH%3DKRB5"
load ./resources/org/apache/ctakes/clinical/pipeline/DefaultFastPipeline.piper
add org.apache.ctakes.core.cc.FileTreeXmiWriter OutputDirectory=C:/<path>
</pre>
### Run Piper File
Open a cmd prompt and cd to CTAKES_HOME. 
* <pre>
bin\runTeradata.bat -p U:/teradata.piper --key <umls-key> -l org/apache/ctakes/dictionary/lookup/fast/<dictionary>.xml
</pre>