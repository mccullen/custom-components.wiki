Collection readers (or CRs) are java classes that read in the documents for the annotation engines (AEs) to process.
- [Delimiter Readers](#delimiterreaders)
  - [Delimiter Reader](#icapacrdelimiterreader)
  - [S3 Delimiter Reader](#icapacrs3delimiterreader)
- [Jdbc Reader](#icapacrjdbcreader)
- [Stress Test Reader](#icapacrstresstestreader)
- [S3 Bucket Reader](#icapacrs3bucketreader)

# Delimiter Readers
The delimiter readers are a collection of readers that read in documents that come in the form of a tabular structure. There should be a header row with at least two columns, one for the document's unique id and another for the text. A delimiter must be used to separate the values in each row. The parser follows the RFC 4180 standard. Double quotes should be used to wrap the column value when the delimiter is included in it. If you must do this and you also need double quotes within the field, you must escape the double quote with an additional double quote. 

Below is a very simple example of a comma delimited value file that contains the required headers (documentId and text) and a two documents. Note that patientId is not required and will be ignored but will not cause any problems. Also note that it is necessary to wrap the text of document 1 in double quotes since the text contains the comma delimiter. This is NOT the case in document 2. The text of document 1 also contains double quotes and, since we had the need to wrap the text in double quotes as mentioned previously, the double quotes within the text need to be escaped with an additional double quote. This is to make it unambiguous to the parser that those particular double quotes are actually part of the text. 
```
documentId,text,patientId
1,"Aristotle said ""Gee, I LOVE philosophy""",100
2,hello world,101
```

# icapa.cr.DelimiterReader
The DelimiterReader will read in any file in your typical file system. For example, it can handle comma separated value (CSV) files, bar separated value (BSV) files, etc. that exist on a standard file system. 
## Configuration Parameters
### InputFile
- **Description**: Path to the input delimiter separated (csv, bsv, etc.) input file. Path can be relative or absolute.
- **Mandatory**: False
- **Default Value**: *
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

# icapa.cr.StressTestReader
Creates documents on the fly to stress test an application. Used for performance testing. 
## Configuration Parameters
### NDocuments
- **Description**: The number of documents to read
- **Mandatory**: True
### Text
- **Description**: The text of the documents
- **Mandatory**: False
- **Default Value**: "Abstract:Cereblon (CRBN), a substrate receptor of the E3 ubiquitin ligase complex CRL4CRBN, is the target of theimmunomodulatory drugs lenalidomide and pomalidomide. Recently, it was demonstrated that binding of thesedrugs to CRBN promotes the ubiquitination and subsequent degradation of two common substrates, transcriptionfactors Aiolos and Ikaros. Here we report that the pleiotropic pathway modifier CC-122, a new chemical entitytermed pleiotropic pathway modifier binds CRBN and promotes degradation of Aiolos and Ikaros in diffuse largeB-cell lymphoma (DLBCL) and T cells in vitro, in vivo and in patients, resulting in both cell autonomous as well asimmunostimulatory effects. In DLBCL cell lines, CC-122-induced degradation or shRNA mediated knockdown ofAiolos and Ikaros correlates with increased transcription of interferon stimulated genes (ISGs) independent ofinterferon production and/or secretion and results in apoptosis in both ABC and GCB-DLBCL cell lines. Ourresults provide mechanistic insight into the cell of origin independent anti-lymphoma activity of CC-122, in contrastto the ABC subtype selective activity of lenalidomide."

# icapa.cr.S3BucketReader
Reads in objects (presumably text documents) given the name of an S3 bucket. This assumes you are running this from an AWS machine with
access to S3 storage. The document text will be set to the full content of the object and a document id annotation will be added. The
document id will be the object's key.
## Configuration Parameters
### Bucket
- **Description**: The bucket that contains all the objects (note files) to read from. 
- **Mandatory**: True
### Prefix
- **Description**: The prefix of the object keys to include. For example, if you only wish to include objects that have a key
beginning with the prefix "/photos", then you would set this to "/photos". If not provided, all objects within the bucket will be included.
- **Mandatory**: False