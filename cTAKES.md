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

# A Very Simple Example
In this example, we will walk through the full process of creating an NLP pipeline using UIMA and cTAKES. We will define our own UIMA components and make use of existing ones provided by cTAKES. 
## Setup
- Download the community version of intellij [here](https://www.jetbrains.com/idea/download/#section=windows). We will use this as our IDE.
- Download java 8 [here](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html). I've had issues using newer versions of Java with cTAKES so use them at your own risk. I also used this for your JAVA_HOME. 
- Open intellij and create a "Maven" project and choose "1.8 java version '1.8.0_261'" as the Project SDK. 
- Name the project something simple like 'simple-example'
- You should now see a project hierarchy with a Maven pom.xml file that we can use to load in cTAKES, UIMA, and other dependencies. 
![](images/project-structure.png)
- Add UIMA dependency to pom.xml
  - Go to [Maven Central](https://mvnrepository.com/repos/central)
  - Search for "Apache UIMA UimaFIT Core" and click on it
  - Click on the latest 2.x.x version. **DO NOT USE VERSION 3.x.x. IT WILL NOT WORK!**
  - Copy and paste the maven XML into the <dependencies> section of pom.xml
- Add cTAKES dependency to pom.xml
  - Go to [Maven Central](https://mvnrepository.com/repos/central)
  - Search for "Apache cTAKES Core" and click on it
  - Click on the latest stable version
  - Copy and paste the maven XML into the <dependencies> section of pom.xml
- Add the rest of cTAKES to your classpath in intellij. Even though we will not be using it in the code, we will
need to add it to our classpath if we want to run ctakes from intellij, which is nice for stepping through the code and debugging. However, this is not strictly necessary if you just want to run cTAKES via runPiperFile.bat. 
  - Right-click the project name "simple-example" -> Open Module Settings -> click on the "+" button -> Jars or directories
  - Navigate to CTAKES_HOME/lib and click "OK". If prompted to choose categories of selected files, select "Classes"
  - Repeat these steps for the following other locations:
    - CTAKES_HOME/desc
    - CTAKES_HOME/resources
- Now your pom.xml should look something like the image below. To actually download the dependencies, click the refresh button on the [Maven Tool Window](https://www.jetbrains.com/help/idea/maven-projects-tool-window.html)
![](images/dependencies.png)

## Run the Default Clinical Pipeline
In cTAKES, we usually use piper files to define our NLP pipeline. To see how this works, let's just do a quick run of 
the default clinical pipeline from within intellij.

**Note**: You must have set the classpath in intellij to the rest of cTAKES in order for you to be able to run
this from intellij, as mentioned above. 
- Create a Main.java class to serve as your entry point into the program
  - right-click on src/main/java -> New -> Java class and call it "Main"
  - Copy the following content:
```java
import org.apache.ctakes.core.config.ConfigParameterConstants;
import org.apache.ctakes.core.pipeline.PipelineBuilder;
import org.apache.ctakes.core.pipeline.PiperFileReader;

public class Main {
    public static final String PIPER_FILE = "C:/<path-to-ctakes_home>/resources/org/apache/ctakes/clinical/pipeline/DefaultFastPipeline.piper";
    public static final String INPUT_DIR = "C:/path/to/input/dir/";
    public static final String OUTPUT_DIR = "C:/path/to/output/dir/";
    public static final String UMLS_KEY = "<umls-key>";

    public static void main(String[] args) throws Exception {
        PiperFileReader piperReader = new PiperFileReader();
        PipelineBuilder builder = piperReader.getBuilder();

        // Set the CLI parameters
        builder.set("umlsKey", UMLS_KEY);
        builder.set(ConfigParameterConstants.PARAM_INPUTDIR, INPUT_DIR);
        builder.set(ConfigParameterConstants.PARAM_PIPER, PIPER_FILE);

        // Add the default CR and CC
        builder.readFiles(INPUT_DIR);
        builder.writeXMIs(OUTPUT_DIR);

        // Load the piper file line by line
        piperReader.loadPipelineFile(PIPER_FILE);

        builder.run();
    }
}
```
Now you should be able to right-click your Main.java file and select "Run" or "Debug" if you want to step through it. This will run the default clinical pipeline
on your notes right from intellij using the notes from INPUT_DIR and writing the output to OUTPUT_DIR. 

A few interesting notes:
- You will notice the DefaultFastPipeline.piper does not specify a CR. A CR is mandatory so, since it is not specified in the .piper file,
we had to add it by calling builder.readFiles(INPUT_DIR). This is basically the same thing as adding "reader FileTreeReader InputDirectory=C:/path/to/input/dir" as
the first line in the piper file. If you did that, then you wouldn't need to call readFiles().
- DefaultFastPipeline.piper also does not have a CC. A CC is not actually mandatory so failing to add one will not cause an error. However, that would be pretty pointless, so we
added it using builder.writeXMIs(OUTPUT_DIR). This is basically the same thing as adding "add FileTreeXmiWriter OutputDirectory=C:/path/to/output/dir" as the
last line in the file. If you did that, then you wouldn't need to call writeXMIs(). 
- You will notice we are setting some "CLI" (command line interface) parameters. It is necessary to do this programmatically since we do not have lines 
in the .piper file for the CR and CC, as described above. 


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