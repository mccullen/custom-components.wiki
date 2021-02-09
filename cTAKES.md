# Terms and Abbreviations
All these terms will be described in more detail later in the document. However, it is useful to define them upfront since they are used so frequently throughout the online documentation that it is basically a prerequisite and often assumed that you know what it means beforehand. You will learn more concretely about these concepts as we step through a very simple example to demonstrate how everything fits together. 

- **Natural Language Processing (NLP)**: 
- **Unstructured Information Management Architecture (UIMA)**: A general purpose java framework (set of tools and libraries) for NLP. "Unstructured Information" refers to data that does not conform to a tabular structure. An example of structured information would be a patient. You could represent a patients in a table by having each row represent a particular patient and each column represent his or her attributes (age, ethnicity, gender, etc.). An example of unstructured information would be things that do not nicely fit into this format such as text documents, video, and audio. Since it is usually text that we are analyzing, sometimes this unstructured information is just referred to as "documents" or, more properly, the **subject of analysis** (SOFA). "Management Architecture" refers to the design strategy used to read, process, and write unstructured information using **UIMA components** (see below). 
- **UIMA Type**: A java class that is used to create model objects to store information about the analysis of unstructured information. For example, the [OntologyConcept](http://ctakes.apache.org/apidocs/4.0.0/org/apache/ctakes/typesystem/type/refsem/OntologyConcept.html) is used to store information related to medical ontologies (codes, coding schemes, etc.)
- **Cas**: A java class that serves as a container for storing UIMA types
- **Jcas**: 
- **UIMA Component**: A component 
  - **Collection Reader (CR)**: 
  - **Analysis Engine (AE)**: 
  - **Cas Consumer (CC)**: 
- **UIMA Pipeline**: 
- **Pipeline**: 
![](images/project-structure.png)
# A Very Simple Example
In this example, we will walk through the full process of creating an NLP pipeline using UIMA and cTAKES. We will define our own UIMA components and make use of existing ones provided by cTAKES. 
## Setup
* Download the community version of intellij [here](https://www.jetbrains.com/idea/download/#section=windows). We will use this as our IDE.
* Download java 8 [here](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html). I've had issues using newer versions of Java with cTAKES so use them at your own risk. I also used this for your JAVA_HOME. 
* Open intellij and create a "Maven" project and choose "1.8 java version '1.8.0_261'" as the Project SDK. 
* Name the project something simple like 'simple-example'
* You should now see a project hierarchy with a Maven pom.xml file that we can use to load in cTAKES, UIMA, and other dependencies. 

## 

# Components
## Collection Readers (CRs)
## Analysis Engines (AEs)
## Cas Consumers

# Pipelines
How do all these components fit together?

# Installation
## User
### bin
### config
### lib
### out
## Developer

# Default Clinical Pipeline

# Customization by Example
TODO: CRs, AEs, CCs, Dictionaries, Pipelines