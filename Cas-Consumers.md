Cas Consumers (or CCs) is the UIMA term for a java class that writes the output of your annotation pipeline somewhere. cTAKES comes with some default CCs such as the FileTreeXmiWriter, but this package includes some additional CCs:
- [Ontology Writers](#ontology-writers)
  - [Column Descriptions](#column-descriptions)
  - [Ontology Cas Consumers](ontology-cas-consumers)
    - [Local File Ontology Writer](#icapacclocalfileontologywriter)
    - [S3 File Ontology Writer](#icapaccs3fileontologywriter)
    - [Jdbc Ontology Writer](#icapaccjdbcontologywriter)

# Ontology Writers
The ontology writers are a collection of CCs that write IdentifiedAnnotations and their OntologyConcepts (each IdentifiedAnnotation can have 0 or many OntologyConcepts) to a flat tabular structure. 

## Column Descriptions
### document_id
- **Description**: The unique id for the document this annotation is a part of
- **Type**: String
### identified_annotation_address
- **Description**: The unique identifier for the IdentifiedAnnotation. This is not necessarily unique for every row. If an IdentifiedAnnotation has more than one OntologyConcept in its ontologyConceptArr, then each element in that array will have a corresponding row with the same identified_annotation_address.
- **Type**: Int
### ontology_concept_address
- **Description**: The unique identifier for the OntologyConcept. This should be unique for every row IF KeepAll=false. Otherwise, all the values EXCEPT for NULL should be unique. A NULL value is only possible IF KeepAll=false AND the IdentifiedAnnotation has an empty ontologyConceptArr.
- **Type**: Int
### begin_index
- **Description**: The start position (character index) of the annotation as a character offset into the note text. For example, if the text of the annotation begins 30 characters into the note, than the begin_index will be 29 (you need to subtract 1 because the begin_index starts at 0, not at 1).
- **Type**: Int
### end_index
- **Description**: The end position (character index) of the annotation as a character offset into the note text. For example, if the text of the annotation ends 40 characters into the note, than the end_index will be 39 (you need to subtract 1 because the end_index starts at 0, not at 1).
- **Type**: Int
### textsem
- **Description**: The full (most derived) class name of the IdentifiedAnnotation. There are a few classes which extend IdentifiedAnnotation so textsem is the name of the most derived class for this annotation.
- **Type**: String
### refsem
- **Description**: The full (most derived) class name of the OntologyConcept. There are a few classes which extend OntologyConcept (such as UMLSConcept) so refsem is the name of the most derived class for this annotation. This will be null if this row represents an IdentifiedAnnotation without any ontology concepts.
- **Type**: String
### conditional_flag
- **Description**: Whether the relationship is conditional or hypothetical. For example, consider the following text from a clinical note: "If the patient's tumor returns, we can treat it with Oxaliplatin." This instantiates a manages/treats relation which should be marked as conditional=true, with the "if" marked as the cue.
- **Type**: Boolean
### generic_flag
- **Description**: Whether the named entity or event is used in a generic way or some other way such as in the context of a person's history.
- **Type**: Boolean
### disambiguated_flag
- **Description**: Word Sense disambiguation: if this named entity is assigned multiple ontologyConcepts, then the OntologyConcept with disambiguated=true is the most likely sense.
- **Type**: Boolean
### umls_cui
- **Description**: The UMLS [concept unique identifier (CUI)](https://www.nlm.nih.gov/research/umls/new_users/online_learning/Meta_005.html)
- **Type**: String
### umls_tui
- **Description**: The UMLS [type unique identifier (TUI)](https://metamap.nlm.nih.gov/SemanticTypesAndGroups.shtml). 
- **Type**: String
### true_text
- **Description**: The text from the note highlighted by this annotation. In other words, the text from begin_index to end_index.
- **Type**: String
### preferred_text
- **Description**: The [preferred term](https://www.nlm.nih.gov/research/umls/new_users/online_learning/Meta_004.html) for the annotation. This is ually the UMLS preferred name. Note that this will only be present IF the OntologyConcept is a UMLSConcept.
- **Type**: String
### code
- **Description**: The code represented by the OntologyConcept. 
- **Type**: String
### polarity
- **Description**: The sentiment of the true_text. Negated=-1
- **Type**: Int (-1|1)
### parts_of_speech
- **Description**: A comma separated list of [part-of-speech tags](https://www.ling.upenn.edu/courses/Fall_2003/ling001/penn_treebank_pos.html) present in the true_text.
- **Type**: 
### coding_scheme
- **Description**: The coding scheme for the OntologyConcept. See the Abbreviation column in the [UMLS Metathesaurus Vocabulary Documentation](https://www.nlm.nih.gov/research/umls/sourcereleasedocs/index.html).
- **Type**: String
### score
- **Description**: The score quantifies word sense disambiguation: if this named entity is assigned multiple ontologyConcepts, the score represents how similar this sense is to surrounding senses (higher scores = more likely to be the correct sense).
- **Type**: Double
### subject
- **Description**: Determines who the entity or event refers to.
- **Type**: String ("patient"|"other", etc.)
### uncertainty
- **Description**: Determines whether the event is uncertain. 1=uncertain. 
- **Type**: Int
### entity_type
- **Description**: The type of named entity. This is determined by the typeID attribute of the IdentifiedAnnotation. If the ID could not be mapped to a known entity type, the value will simply be the typeId
- **Type**: String ("unknown"|"drug"|"disorder"|"finding"|"procedure"|"anatomical site"|"clinical attribute"|"device"|"lab"|"phenomena")
### segment
- **Description**:
- **Type**: 
### discovery_technique
- **Description**: Specifies how the entity was discovered. This is determined by the discovertyTechniqueId attribute of the IdentifiedAnnotation. If the ID could not be mapped to a known discovery technique, the value will simply be the discoveryTechniqueId.
- **Type**: String ("dict lookup"|"gold annotation")
### history_of
- **Description**: Determines whether the entity or event refers to the subject's history. If it referes to the subject's history, the value will be 1. Otherwise, it will be 0.
- **Type**: Int (0|1)
### oid
- **Description**: ???
- **Type**: String
### oui
- **Description**: Holds the rxnorm unique identifier for a given drug mention.
- **Type**: String

## Ontology Cas Consumers

### icapa.cc.LocalFileOntologyWriter
#### Configuration Parameters
##### Delimiter
- **Description**: The single character delimiter to use to separate the column values. Note that this CAN be a UTF-16 encoded value, which is useful if you want to use a non-typeable character so it is unlikely that double quotes will be used to wrap your column value to account for when the delimiter is present in the column value. For example, if the true_text column value has a ',' in it (say your text is: hello, world) and that is also your delimiter, then the column value will be wrapped in double quotes (like "hello, world") so the comma in the true_text field is not mistaken as the delimiter. If you want to prevent this, you could use Delimiter=\u0001 to specify START OF HEADER (SOH) as your delimiter. 
- **Mandatory**: False
- **Default Value**: ','
##### KeepAll
- **Description**: True if you want to keep ALL IdentifiedAnnotations, including those that do not have any associated OntologyConcepts. If an IdentifiedAnnotation does not have any OntologyConcepts, then NULL will be inserted for each of the OntologyConcept features. If set to false, only IdentifiedAnnotations with OntologyConcepts will be inserted into the annotation Table. 
- **Mandatory**: False
- **Default Value**: True
##### OutputFile
- **Description**: The absolute file path to write the output to.
- **Mandatory**: True
##### Append
- **Description**: If the OutputFile exists and this is set to true, results will be appended to the already existing file. Otherwise, 
the file will be overridden.
- **Mandatory**: False
- **Default Value**: True

### icapa.cc.S3FileOntologyWriter
#### Configuration Parameters
##### Delimiter
See [here](#delimiter)
##### KeepAll
See [here](#keepall)
##### Bucket
- **Description**: The name of the bucket to write to
- **Mandatory**: True
##### Key
- **Description**: The name of the key within the bucket to write to.
- **Mandatory**: True


### icapa.cc.JdbcOntologyWriter
Writes IdentifiedAnnotations to a single flat table. If the table does not exist, it will be created. Otherwise, it will assume the correct schema and attempt to insert into it. The table will be created using the following statement (note that the configuration parameters in displayed in angle brackets):
```sql
CREATE TABLE <Table> (
      <DocumentIdColAndDatatype>,
      identified_annotation_address INT,
      ontology_concept_address INT,
      begin_index INT,
      end_index INT,
      textsem VARCHAR(100),
      refsem VARCHAR(100),
      conditional_flag INT,
      generic_flag INT,
      disambiguated_flag INT,
      umls_cui VARCHAR(100),
      umls_tui VARCHAR(100),
      true_text VARCHAR(100),
      preferred_text VARCHAR(100),
      code VARCHAR(100),
      polarity INTEGER,
      parts_of_speech VARCHAR(100),
      coding_scheme VARCHAR(100),
      score DECIMAL(5,2),
      subject VARCHAR(100),
      uncertainty INTEGER,
      entity_type VARCHAR(100),
      segment VARCHAR(100),
      discovery_technique VARCHAR(100),
      history_of INT,
      oid VARCHAR(100),
      oui VARCHAR(100), 
      <CreateTableSuffix>
);
```

#### Configuration Parameters
##### DriverClassName
- **Description**: The full class name of the jdbc driver. Make sure that the driver is on the java CLASSPATH (I usually put it in CTAKES_HOME/lib)
- **Mandatory**: True
##### URL
- **Description**: The UTF-8 encoded url to use to hook up the jdbc driver specified by DriverClassName. Using an encoded url is useful if, for example, your url needs to contain equal to (=) signs. Since the equal to character is not allowed in configuration parameter values (it is a key character reserved for specifying parameter=value pairs), you can use %3D instead.
- **Mandatory**: True
##### Username
- **Description**: The username to use to log into the database. If not provided, the reader will attempt to connect using only the URL.
- **Mandatory**: False
##### Password
- **Description**: The password to use to log into the database. If not provided, the reader will attempt to connect using only the URL.
- **Mandatory**: False
##### Table
- **Description**: The FULL name of the table you want to write to. For example My_Databalse.My_Schema.My_Table. 
- **Mandatory**: True
##### CreateTableSuffix
- **Description**: Any additional lines you want to add to the end of the CREATE TABLE statement. This may be useful for adding an autoincrementing identity column. For example, if you wanted to add an auto-increment column with a primary key constraint in teradata you could set this to "Annotation_Id INT NOT NULL GENERATED BY DEFAULT AS IDENTITY, CONSTRAINT pk PRIMARY KEY (Annotation_Id)". 
- **Mandatory**: False
##### DocumentIdColAndDatatype
- **Description**: The name and datatype of the document id column that will be inserted into your annotation Table. This will be a VARCHAR by default because the DocumentIdAnnotation's documentId feature is a String. If you choose another datatype such as INT, then you MUST ensure that the documentId can be cast to an INT. The documentId for a given document is usually set by the collection reader so consult its documentation to make sure the documentId gets set correctly. 
- **Mandatory**: False
- **Default Value**: "document_id VARCHAR(100)"
##### KeepAll
See [here](#keepall)
##### BatchSize
- **Description**: The size of the batch for inserting into the Table. If this is set to 0 or 1, then batches will not be used. Each annotation will be inserted into the Table via an INSERT statement. If you do not use batches, then EACH of these INSERT statements will be sent across the network to the database independently, which is inefficient. But if you set BatchSize to 100, then 100 INSERT statements will be batched together and sent across the network at once. However, the risk with setting this too high is that the network payload (with 100 INSERT statements, for example) is greater. Also, there is a greater risk of something going wrong (an error being thrown, losing connection, etc.) and ruining the whole batch.
- **Mandatory**: False
- **Default Value**: 0