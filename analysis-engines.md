Analysis Engines (or AEs) are java classes that process documents (add annotations to the CAS) from the collection reader.
- [Time Annotator](#icapaaetimeannotator)
- [Disorder Regex Annotator](#icapaaetimeannotator)

# icapa.ae.TimeAnnotator
Annotator the simply times the execution of your entire NLP process. When the annotator is destroyed, it logs the execution time in miliseconds. I usually add it 
just after the CR.

# icapa.ae.DisorderRegexAnnotator
Adds an DiseaseDisorderMention annotation with a UmlsConcept based on a regular expression. The parts of the document that match the regular expression
configuration parameter will be added to the CAS as a DiseaseDisorderMention with a single UmlsConcept in the OntologyConceptArr. The attributes of the
UmlsConcept will be determined by the other configuration parameters. The begin and end properties that determine the begin/end index of the span
will be set automatically. The TypeID will automatically be set to CONST.NE_TYPE_ID_DISORDER (2) and the DiscoveryTechnique will automatically be 
set to NE_DISCOVERTY_TECH_EXPLICIT_AE (3).
## Configuration Parameters
### Regex
- **Description**: The regular expression to match. Matching spans in the document text will be added to the CAS as a DiseaseDisorderMention.
- **Mandatory**: True
### Cui
- **Description**: The UMLS CUI to set on the UmlsConcept annotation of the DiseaseDisorderMention
- **Mandatory**: False
- **Default Value**: Null
### PreferredText
- **Description**: The preferred text to set on the UmlsConcept annotation of the DiseaseDisorderMention
- **Mandatory**: False
- **Default Value**: Null
### CodingScheme
- **Description**: The coding scheme to set on the UmlsConcept annotation of the DiseaseDisorderMention
- **Mandatory**: False
- **Default Value**: Null
### Code
- **Description**: The code to set on the UmlsConcept annotation of the DiseaseDisorderMention
- **Mandatory**: False
- **Default Value**: Null