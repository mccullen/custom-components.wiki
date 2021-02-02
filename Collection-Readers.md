Collection readers (or CRs) are java classes that read in the documents for the annotation engines (AEs) to process.
- [Delimiter Readers](#delimiterreaders)
  - [Delimiter Reader](#icapacrdelimiterreader)
  - [S3 Delimiter Reader](#icapacrs3delimiterreader)
- [Jdbc Reader](#icapacrjdbcreader)

# Delimiter Readers
The delimiter readers are a collection of readers that read in documents that come in the form of a tabular structure. There should be a header row with at least two columns, one for the document's unique id and another for the text. A delimiter must be used to separate the values in each row. Double quotes should be used to wrap the column value when the delimiter is included in it. If you must do this and you also need double quotes within the field, you must escape the double quote with a backslash. Below is a very simple example of a comma delimited value file that contains the required headers (documentId and text) and a single document. Note that patientId is not required and will be ignored but will not cause any problems. Also note that it is necessary to wrap the text of document 1 in double quotes since the text contains the comma delimiter. This is NOT the case in document 2. The text of document 1 also contains double quotes and, since we had the need to wrap the text in double quotes as mentioned previously, the double quotes within the text need to be escaped with a backslash. This is to make it unambiguous to the parser that those particular double quotes are actually part of the text. 
<pre>
documentId,text,patientId
1,"Aristotle said \"Gee, I LOVE philosophy\"",100
2,hello world,101
</pre>

**Important Note**: ENSURE that your text does not end with the backslash escape character, particularly in cases where you have had to wrap the text in double quotes so it could contain the delimiter. If the last character is the backslash escape character, then the parser will consider the following double quote as escaped (that is, part of the text) when in reality it is supposed to indicate the end of the text field. If you are using a common delimiter and will likely require escaping double quotes, then I recommend that you simply add a space to the end of the note to ensure you do not end with a backslash. 

# icapa.cr.DelimiterReader
The DelimiterReader will read in any file in your typical file system. For example, it can handle comma separated value (CSV) files, bar separated value (BSV) files, etc. that exist on a standard file system. 
## Configuration Parameters
### RowStart
- **Description**: The row to start processing notes on. This value is inclusive and starts at 0. So if you leave it at the default value of 0, the reader will start reading in documents starting at the first row. 
- **Mandatory**: False
- **Default Value**: 0
### RowEnd
- **Description**: The row to stop processing notes on. This value is inclusive and starts at 0. So, if you set this to 10, then that last document that will be processed will be the 11th document (add 1 since it starts at 0). If set to -1, then the reader will automatically process until there are no more lines left in the file.
- **Mandatory**: False
- **Default Value**: -1 (-1 means the reader will continue processing until there are no more lines left)
### NoteColumnName
- **Description**: The name of the column that contains the notes to be processed.
- **Mandatory**: False
- **Default Value**: "note"
### DocumentIdColumnName
- **Description**: The name of the column that contains the unique identifier for the document. The collection reader will use this 
- **Mandatory**: False
- **Default Value**: "documentId"
### Delimiter
- **Description**: The single character delimiter used to separate values in the input file. Note that this can be a UTF-16 encoded unicode character. Just specify the UTF-16 hex. For example, if you want to use a character that you will not have to escape since it can't be typed, you could use Delimiter=\u0001 (start of heading (SOA)). 
- **Mandatory**: False
- **Default Value**: ','

# icapa.cr.S3DelimiterReader
The S3DelimiterReader functions the same as the regular [DelimiterReader](#DelimiterReader) but reads from a file in an S3 bucket rather than your typical hierarchical file system. Thus, rather than providing an InputFile, you must provide the Bucket and Key. 
## Configuration Parameters
### RowStart
See [here](#rowstart)
### RowEnd
See [here](#rowend)
### NoteColumnName
See [here](#notecolumnname)
### DocumenIdColumnName
See [here](#documentidcolumnname)
### Delimiter
See [here](#delimiter)
### Bucket
- **Description**: The S3 bucket where the input file resides
- **Mandatory**: True
### Key
- **Description**: The key for the S3 bucket that specifies the input file
- **Mandatory**: True


# icapa.cr.JdbcReader
Reads in documents row by row from a SQL query. This should work with any SQL database that has a JDBC driver. Download the jar for the driver for your database and put in in CTAKES_HOME/lib and then specify the configuration parameters below to connect. You will need to consult the documentation for your driver to figure out the DriverClassName and URL.
## Configuration Parameters
### SqlStatement
- **Description**: The UTF-8 encoded SQL statement to retrieve the documents. Using an encoded statement is useful if, for example, your query needs to contain equal to (=) signs. Since the equal to character is not allowed in configuration parameter values (it is a key character reserved for specifying parameter=value pairs), you can use %3D instead. For example, you could set SqlStatement="SELECT Document_Id, Text FROM DB.Documents WHERE DocumentId >%3D 200". This statement will select all documents with Document_Id >= 200.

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
In most cases, you can simply open a cmd prompt and cd to CTAKES_HOME and run the piper file like normal:
<pre>
bin\runPiperFile.bat -p <piperfile> --key <umls-key> -l org/apache/ctakes/dictionary/lookup/fast/<dictionary>.xml
</pre>
runPiperFile.bat is basically a wrapper over a java command that executes the cTAKES PiperFileRunner.

However, if you are using Teradata with certain security settings such as LOGMECH=KRB5 with single company sign on, you may need to set certain -Djava.security arguments. I was able to find these arguments in the .ini file located in C:\Program Files\Teradata\Client\17.00\Teradata Studio nt-x8664. Then I created a new file in CTAKES_HOME/bin called "runTeradata.bat" and copied in contents of runPiperFile.bat and added all the -Djava.security arguments to the java command at the end of the file. You can view the example in the resources directory of this repository. Then you should be able to run using that file instead of runPiperFile.bat. 