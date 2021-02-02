Below are some common use cases that demonstrate how to use the components in this package (CRs, AEs, and CCs) to construct an NLP pipeline. Each pipeline begins with a CR that reads the documents and a series of AEs to annotate them and CCs to write the output somewhere. 

* [JdbcReader (Teradata) &#8594; Default Clinical Pipeline &#8594; XMI Files](#jdbcreader-teradata--default-clinical-pipeline--xmi-files): Use the JdbcReader to read documents from Teradata, process them using AEs from the cTAKES default clinical pipeline, and output the results to XMI files using the cTAKES FileTreeXmiWriter.
* [JdbcReader (Teradata) &#8594; Default Clinical Pipeline &#8594; JdbcOntologyWriter (Teradata)](#JdbcReader (Teradata) &#8594; Default Clinical Pipeline &#8594; JdbcOntologyWriter (Teradata)): Use the JdbcReader to read documents from Teradata, process them using AEs from the default clinical pipeline, and write the output to a table in Teradata using the JdbcWriter.

# JdbcReader (Teradata) &#8594; Default Clinical Pipeline &#8594; XMI Files
## Piper File
In this example, we use the [Default Clinical Pipeline](https://cwiki.apache.org/confluence/display/CTAKES/Default+Clinical+Pipeline#:~:text=The%20Default%20Clinical%20Pipeline%20produces,for%20negation%2C%20uncertainty%20and%20subject.) with our JdbcReader and write the output using the FileTreeXmiWriter that comes packaged with cTAKES.
```
reader icapa.cr.JdbcReader SqlStatement="SELECT * FROM ICAPA.NLP_TBI_Note ORDER BY NLP_TBI_Note_Id;" DocTextColName=NOTE DriverClassName="com.teradata.jdbc.TeraDriver" DocumentIdColumnName=NLP_TBI_Note_Id URL="jdbc:teradata://EDWP/CHARSET%3DUTF8,ENCRYPTDATA%3DON,TCP%3DKEEPALIVE,TMODE%3DANSI,LOGMECH%3DKRB5"
load ./resources/org/apache/ctakes/clinical/pipeline/DefaultFastPipeline.piper
add org.apache.ctakes.core.cc.FileTreeXmiWriter OutputDirectory=C:/<path>
```
## Run Piper File
In most cases, you can simply open a cmd prompt and cd to CTAKES_HOME and run the piper file like normal:
<pre>
bin\runPiperFile.bat -p <piperfile> --key <umls-key> -l org/apache/ctakes/dictionary/lookup/fast/<dictionary>.xml
</pre>
runPiperFile.bat is basically a wrapper over a java command that executes the cTAKES PiperFileRunner.

However, if you are using Teradata with certain security settings such as LOGMECH=KRB5 with single company sign on, you may need to set certain -Djava.security arguments. I was able to find these arguments in the .ini file located in C:\Program Files\Teradata\Client\17.00\Teradata Studio nt-x8664. Then I created a new file in CTAKES_HOME/bin called "runTeradata.bat" and copied in contents of runPiperFile.bat and added all the -Djava.security arguments to the java command at the end of the file. You can view the example in the resources directory of this repository. Then you should be able to run using that file instead of runPiperFile.bat. 

# JdbcReader (Teradata) &#8594; Default Clinical Pipeline &#8594; JdbcOntologyWriter (Teradata)