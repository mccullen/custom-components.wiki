Below are some common use cases that demonstrate how to use the components in this package (CRs, AEs, and CCs) to construct an NLP pipeline. Each pipeline begins with a CR that reads the documents and a series of AEs to annotate them and CCs to write the output somewhere. 

* [JdbcReader (Teradata) &#8594; Default Clinical Pipeline &#8594; XMI Files](#jdbcreader-teradata--default-clinical-pipeline--xmi-files): Use the JdbcReader to read documents from Teradata, process them using AEs from the cTAKES default clinical pipeline, and output the results to XMI files using the cTAKES FileTreeXmiWriter.
* [JdbcReader (Teradata) &#8594; Default Clinical Pipeline &#8594; JdbcOntologyWriter (Teradata)](#jdbcreader-teradata--default-clinical-pipeline--jdbcontologywriter-teradata): Use the JdbcReader to read documents from Teradata, process them using AEs from the default clinical pipeline, and write the output to a table in Teradata using the JdbcWriter.

# JdbcReader (Teradata) &#8594; Default Clinical Pipeline &#8594; XMI Files
In this example, we read in documents using our JdbcReader, process them using the [Default Clinical Pipeline](https://cwiki.apache.org/confluence/display/CTAKES/Default+Clinical+Pipeline#:~:text=The%20Default%20Clinical%20Pipeline%20produces,for%20negation%2C%20uncertainty%20and%20subject.), and write the output to XMI files using the FileTreeXmiWriter that comes packaged with cTAKES. In short, this example simply replaces the ctakes FileTreeReader with our JdbcReader. So, rather than reading in documents from files in a folder, you are reading in documents from a SQL query. 

## Download the Release
You will need to download the [latest release](https://github.com/mccullen/custom-components/releases) and drop the .jar file in CTAKES_HOME/lib. This will allow you to use our custom components for ctakes.

## Piper File
You need to define a [piper file](https://cwiki.apache.org/confluence/display/CTAKES/Piper+Files) to customize your pipeline. You will need to customize some of the configuration parameters to connect to your database. See the [JdbcReader Documentation](Collection-Readers/#IcapaCrJdbcReader).
```
reader icapa.cr.JdbcReader SqlStatement="SELECT NLP_TBI_Note_Id, NOTE FROM ICAPA.NLP_TBI_Note ORDER BY NLP_TBI_Note_Id;" DocTextColName=NOTE DriverClassName="com.teradata.jdbc.TeraDriver" DocumentIdColumnName=NLP_TBI_Note_Id URL="jdbc:teradata://EDWP/CHARSET%3DUTF8,ENCRYPTDATA%3DON,TCP%3DKEEPALIVE,TMODE%3DANSI,LOGMECH%3DKRB5"
load ./resources/org/apache/ctakes/clinical/pipeline/DefaultFastPipeline.piper
add org.apache.ctakes.core.cc.FileTreeXmiWriter OutputDirectory=C:/<path>
```
## Set up Jdbc Driver and Configure Database
Different databases will provide their own JdbcDriver which conforms to the Jdbc standard. You will need to google for the driver for your specific database. This should come in the form of a .jar file, which you can simply drop in CTAKES_HOME/lib so it ends up on the java classpath. Consult the documentation for your driver and take note of the driver class name along with any other information necessary to connect to your database. The teradata driver is located [here](https://downloads.teradata.com/download/connectivity/jdbc-driver) and the documentation is [here](https://teradata-docs.s3.amazonaws.com/doc/connectivity/jdbc/reference/current/frameset.html). 

**Important Note**: You must ensure that your database is configured to allow applications to connect to it. If you don't, you will get an error. Consult the documentation for your database. Alternatively, simply try to run it and, if you encounter an error, google for the solution like a true software engineer. 

## Run Piper File
In most cases, you can simply open a cmd prompt and cd to CTAKES_HOME and run the piper file like normal:
```
bin\runPiperFile.bat -p <piperfile> --key <umls-key> -l org/apache/ctakes/dictionary/lookup/fast/<dictionary>.xml
```
runPiperFile.bat is basically a wrapper over a java command that executes the cTAKES PiperFileRunner.

However, if you are using Teradata with certain security settings such as LOGMECH=KRB5 with single company sign on, you may need to set certain -Djava.security arguments. I was able to find these arguments in the .ini file located in 
```
C:\Program Files\Teradata\Client\17.00\Teradata Studio nt-x8664
```
Then I created a new file in CTAKES_HOME/bin called [runTeradata.bat](https://github.com/mccullen/custom-components/blob/master/reference/piper-files/teradata.piper) and copied in contents of runPiperFile.bat and added all the -Djava.security arguments to the java command at the end of the file. Then you should be able to run using that file instead of runPiperFile.bat. 

# JdbcReader (Teradata) &#8594; Default Clinical Pipeline &#8594; JdbcOntologyWriter (Teradata)
This example is the same as [this one](#jdbcreader-teradata--default-clinical-pipeline--xmi-files) but replaces the ctakes FileTreeXmiWriter with our JdbcOntologyWriter. Thus, the only real difference is in the piper file definition.
## Piper File
First, you will need to define a [piper file](https://cwiki.apache.org/confluence/display/CTAKES/Piper+Files) to customize your pipeline. You will need to customize some of the configuration parameters to connect to your database. See the [JdbcReader Documentation](Collection-Readers/#IcapaCrJdbcReader) and [JdbcWriter Documentation](Cas-Consumers/#IcapaCcJdbcOntologyWriter).
```
reader icapa.cr.JdbcReader SqlStatement="SELECT NOTE, NLP_TBI_Note_Id FROM ICAPA.NLP_TBI_Note WHERE NLP_TBI_Note_Id > 25619 ORDER BY NLP_TBI_Note_Id;" DocTextColName=NOTE DriverClassName="com.teradata.jdbc.TeraDriver" DocumentIdColumnName=NLP_TBI_Note_Id URL="jdbc:teradata://EDWP/CHARSET%3DUTF8,ENCRYPTDATA%3DON,TCP%3DKEEPALIVE,TMODE%3DANSI,LOGMECH%3DKRB5"
load ./resources/org/apache/ctakes/clinical/pipeline/DefaultFastPipeline.piper
add icapa.cc.JdbcOntologyWriter BatchSize=100 Table="ICAPA.NLP_TBI_Annotation" KeepAll=false DocumentIdColAndDatatype="NLP_TBI_Note_Id INT" CreateTableSuffix="NLP_TBI_Annotation_Id INT NOT NULL GENERATED BY DEFAULT AS IDENTITY, CONSTRAINT pk PRIMARY KEY (NLP_TBI_Annotation_Id)" DriverClassName="com.teradata.jdbc.TeraDriver" URL="jdbc:teradata://EDWP/CHARSET%3DUTF8,ENCRYPTDATA%3DON,TCP%3DKEEPALIVE,TMODE%3DANSI,LOGMECH%3DKRB5"
```

After you have done that, the steps to [set up the jdbc driver and configure the database](#Set-up-Jdbc-Driver-and-Configure-Database) and [run the  piper file](#run-piper-file) are the same as in the previous example. Make sure you have [downloaded the latest release](#Download-the-Release) and put it in CTAKES_HOME/lib!

test