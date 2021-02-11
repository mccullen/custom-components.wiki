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
  - **Interesting Note**: You will notice that the classpath is set to these locations in runPiperFile.bat too. That is how
  I found out that this was necessary to do in intellij. This file basically wraps a java command which sets the classpath and executes
  the main() method in PiperFileRunner.java. A lot of the code in this first example is taken from there.
- Now your pom.xml should look something like the image below. To actually download the dependencies, click the refresh button on the [Maven Tool Window](https://www.jetbrains.com/help/idea/maven-projects-tool-window.html)
![](images/dependencies.png)

## Run the Default Clinical Pipeline
In cTAKES, we usually use piper files to define our NLP pipeline. To see how this works, let's just do a quick run of 
the default clinical pipeline from within intellij.

First, lets create an input directory with some test clinical notes and an output directory where cTAKES can
write the results. A good convention to follow would be:
```
root/
  notes/
    patient-1/
      note-1.txt
      note-2.txt
      ...
    patient-2/
      note-1.txt
      note-2.txt
    ...
  annotations/
```
The 'notes' directory is your input directory with the notes for each patient. Note that we also created a directory within 'notes' 
for each patient. This is not required, but I decided to do it this way just to show you that cTAKES can handle it. The cTAKES FileTreeXmiWriter CC will 
write the annotations for each note to an output directory, 'annotations' in this structure. It will have the same structure as the notes directory,
but will have xmi files rather than txt files that contain the annotations in an xmi format. 

For our example, lets just do one patient with one note to keep things simple. This will be our sample note for patient-1:

``
The patient says they took 325 mg aspirin for knee pain.
```

Now let's create a Main.java class to serve as your entry point into the program.
**Note**: You must have set the classpath in intellij to the rest of cTAKES in order for you to be able to run
this from intellij, as mentioned above. 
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
- This is basically a simplified version of PiperFileRunner.java in the cTAKES source code. runPiperFile.bat is just a batch file that wraps a java 
command that executes the main() in that class and sets the classpath accordingly.

Let's look at the output file. It should look something like this:
```xmi
<?xml version="1.0" encoding="UTF-8"?>
<xmi:XMI xmlns:xmi="http://www.omg.org/XMI" xmlns:util="http:///org/apache/ctakes/typesystem/type/util.ecore" xmlns:tcas="http:///uima/tcas.ecore" xmlns:cas="http:///uima/cas.ecore" xmlns:type10="http:///org/cleartk/syntax/constituent/type.ecore" xmlns:ne="http:///org/cleartk/type/ne.ecore" xmlns:textsem="http:///org/apache/ctakes/typesystem/type/textsem.ecore" xmlns:types2="http:///org/apache/ctakes/assertion/zoner/types.ecore" xmlns:type6="http:///org/apache/ctakes/smokingstatus/i2b2/type.ecore" xmlns:refsem="http:///org/apache/ctakes/typesystem/type/refsem.ecore" xmlns:type11="http:///org/cleartk/syntax/dependency/type.ecore" xmlns:type="http:///de/tudarmstadt/ukp/dkpro/core/api/metadata/type.ecore" xmlns:type14="http:///org/cleartk/util/type.ecore" xmlns:assertion="http:///org/apache/ctakes/typesystem/type/temporary/assertion.ecore" xmlns:type8="http:///org/cleartk/score/type.ecore" xmlns:syntax="http:///org/apache/ctakes/typesystem/type/syntax.ecore" xmlns:type9="http:///org/cleartk/srl/type.ecore" xmlns:type2="http:///org/apache/ctakes/constituency/parser/uima/type.ecore" xmlns:types="http:///org/apache/ctakes/assertion/medfacts/types.ecore" xmlns:type7="http:///org/apache/ctakes/smokingstatus/type.ecore" xmlns:relation="http:///org/apache/ctakes/typesystem/type/relation.ecore" xmlns:type12="http:///org/cleartk/timeml/type.ecore" xmlns:type5="http:///org/apache/ctakes/sideeffect/type.ecore" xmlns:type15="http:///org/cleartk/ne/type.ecore" xmlns:type13="http:///org/cleartk/token/type.ecore" xmlns:structured="http:///org/apache/ctakes/typesystem/type/structured.ecore" xmlns:textspan="http:///org/apache/ctakes/typesystem/type/textspan.ecore" xmlns:libsvm="http:///org/apache/ctakes/smokingstatus/type/libsvm.ecore" xmlns:type3="http:///org/apache/ctakes/coreference/type.ecore" xmlns:type4="http:///org/apache/ctakes/drugner/type.ecore" xmi:version="2.0">
  <cas:NULL xmi:id="0"/>
  <tcas:DocumentAnnotation xmi:id="8" sofa="1" begin="0" end="56" language="x-unspecified"/>
  <structured:DocumentID xmi:id="13" documentID="patient-1-1"/>
  <structured:DocumentIdPrefix xmi:id="15" documentIdPrefix=""/>
  <structured:DocumentPath xmi:id="17" documentPath="C:\root\vdt\icapa\nlp\apache-ctakes-4.0.0\testdata\notes\100\patient-1-1.txt"/>
  <textspan:Segment xmi:id="19" sofa="1" begin="0" end="56" id="SIMPLE_SEGMENT"/>
  <textspan:Sentence xmi:id="25" sofa="1" begin="0" end="56" sentenceNumber="0"/>
  <syntax:WordToken xmi:id="31" sofa="1" begin="0" end="3" tokenNumber="0" partOfSpeech="DT" capitalization="1" numPosition="0"/>
  <syntax:WordToken xmi:id="43" sofa="1" begin="4" end="11" tokenNumber="1" partOfSpeech="NN" capitalization="0" numPosition="0"/>
  <syntax:WordToken xmi:id="55" sofa="1" begin="12" end="16" tokenNumber="2" partOfSpeech="VBZ" capitalization="0" numPosition="0"/>
  <syntax:WordToken xmi:id="67" sofa="1" begin="17" end="21" tokenNumber="3" partOfSpeech="PRP" capitalization="0" numPosition="0"/>
  <syntax:WordToken xmi:id="79" sofa="1" begin="22" end="26" tokenNumber="4" partOfSpeech="VBD" capitalization="0" numPosition="0"/>
  <syntax:WordToken xmi:id="100" sofa="1" begin="31" end="33" tokenNumber="6" partOfSpeech="NNS" capitalization="0" numPosition="0"/>
  <syntax:WordToken xmi:id="112" sofa="1" begin="34" end="41" tokenNumber="7" partOfSpeech="NN" capitalization="0" numPosition="0"/>
  <syntax:WordToken xmi:id="124" sofa="1" begin="42" end="45" tokenNumber="8" partOfSpeech="IN" capitalization="0" numPosition="0"/>
  <syntax:WordToken xmi:id="136" sofa="1" begin="46" end="50" tokenNumber="9" partOfSpeech="NN" capitalization="0" numPosition="0"/>
  <syntax:WordToken xmi:id="148" sofa="1" begin="51" end="55" tokenNumber="10" partOfSpeech="NN" capitalization="0" numPosition="0"/>
  <syntax:NumToken xmi:id="91" sofa="1" begin="27" end="30" tokenNumber="5" partOfSpeech="CD" numType="1"/>
  <syntax:PunctuationToken xmi:id="160" sofa="1" begin="55" end="56" tokenNumber="11" partOfSpeech="."/>
  <textsem:MeasurementAnnotation xmi:id="168" sofa="1" begin="27" end="33" id="0" typeID="0" discoveryTechnique="0" confidence="0.0" polarity="0" uncertainty="0" conditional="false" generic="false" historyOf="0"/>
  <syntax:Chunk xmi:id="186" sofa="1" begin="0" end="11" chunkType="NP"/>
  <syntax:Chunk xmi:id="191" sofa="1" begin="12" end="16" chunkType="VP"/>
  <syntax:Chunk xmi:id="196" sofa="1" begin="17" end="21" chunkType="NP"/>
  <syntax:Chunk xmi:id="201" sofa="1" begin="22" end="26" chunkType="VP"/>
  <syntax:Chunk xmi:id="206" sofa="1" begin="27" end="41" chunkType="NP"/>
  <syntax:Chunk xmi:id="211" sofa="1" begin="34" end="55" chunkType="NP"/>
  <syntax:Chunk xmi:id="216" sofa="1" begin="42" end="45" chunkType="PP"/>
  <syntax:Chunk xmi:id="221" sofa="1" begin="46" end="55" chunkType="NP"/>
  <textsem:MedicationMention xmi:id="294" sofa="1" begin="34" end="41" id="0" ontologyConceptArr="256 226 276 246 266 236" typeID="1" discoveryTechnique="1" confidence="0.0" polarity="1" uncertainty="0" conditional="false" generic="false" subject="patient" historyOf="0"/>
  <textsem:SignSymptomMention xmi:id="337" sofa="1" begin="46" end="55" id="0" ontologyConceptArr="324" typeID="3" discoveryTechnique="1" confidence="0.0" polarity="1" uncertainty="0" conditional="false" generic="false" subject="patient" historyOf="0"/>
  <textsem:SignSymptomMention xmi:id="380" sofa="1" begin="51" end="55" id="0" ontologyConceptArr="367" typeID="3" discoveryTechnique="1" confidence="0.0" polarity="1" uncertainty="0" conditional="false" generic="false" subject="patient" historyOf="0"/>
  <textsem:ProcedureMention xmi:id="423" sofa="1" begin="46" end="50" id="0" ontologyConceptArr="410" typeID="5" discoveryTechnique="1" confidence="0.0" polarity="1" uncertainty="0" conditional="false" generic="false" subject="patient" historyOf="0"/>
  <textsem:AnatomicalSiteMention xmi:id="464" sofa="1" begin="46" end="50" id="0" ontologyConceptArr="451" typeID="6" discoveryTechnique="1" confidence="0.0" polarity="1" uncertainty="0" conditional="false" generic="false" subject="patient" historyOf="0"/>
  <syntax:ConllDependencyNode xmi:id="485" sofa="1" begin="0" end="56" id="0"/>
  <syntax:ConllDependencyNode xmi:id="499" sofa="1" begin="0" end="3" id="1" form="The" lemma="the" cpostag="DT" postag="DT" feats="_" head="513" deprel="det" pdeprel="_"/>
  <syntax:ConllDependencyNode xmi:id="513" sofa="1" begin="4" end="11" id="2" form="patient" lemma="patient" cpostag="NN" postag="NN" feats="_" head="527" deprel="nsubj" pdeprel="_"/>
  <syntax:ConllDependencyNode xmi:id="527" sofa="1" begin="12" end="16" id="3" form="says" lemma="say" cpostag="VBZ" postag="VBZ" feats="_" head="485" deprel="root" pdeprel="_"/>
  <syntax:ConllDependencyNode xmi:id="541" sofa="1" begin="17" end="21" id="4" form="they" lemma="they" cpostag="PRP" postag="PRP" feats="_" head="555" deprel="nsubj" pdeprel="_"/>
  <syntax:ConllDependencyNode xmi:id="555" sofa="1" begin="22" end="26" id="5" form="took" lemma="take" cpostag="VBD" postag="VBD" feats="_" head="527" deprel="ccomp" pdeprel="_"/>
  <syntax:ConllDependencyNode xmi:id="569" sofa="1" begin="27" end="30" id="6" form="325" lemma="0" cpostag="CD" postag="CD" feats="_" head="583" deprel="num" pdeprel="_"/>
  <syntax:ConllDependencyNode xmi:id="583" sofa="1" begin="31" end="33" id="7" form="mg" lemma="mg" cpostag="NNS" postag="NNS" feats="_" head="555" deprel="dobj" pdeprel="_"/>
  <syntax:ConllDependencyNode xmi:id="597" sofa="1" begin="34" end="41" id="8" form="aspirin" lemma="aspirin" cpostag="NN" postag="NN" feats="_" head="555" deprel="npadvmod" pdeprel="_"/>
  <syntax:ConllDependencyNode xmi:id="611" sofa="1" begin="42" end="45" id="9" form="for" lemma="for" cpostag="IN" postag="IN" feats="_" head="555" deprel="prep" pdeprel="_"/>
  <syntax:ConllDependencyNode xmi:id="625" sofa="1" begin="46" end="50" id="10" form="knee" lemma="knee" cpostag="NN" postag="NN" feats="_" head="639" deprel="nn" pdeprel="_"/>
  <syntax:ConllDependencyNode xmi:id="639" sofa="1" begin="51" end="55" id="11" form="pain" lemma="pain" cpostag="NN" postag="NN" feats="_" head="611" deprel="pobj" pdeprel="_"/>
  <syntax:ConllDependencyNode xmi:id="653" sofa="1" begin="55" end="56" id="12" form="." lemma="." cpostag="." postag="." feats="_" head="527" deprel="punct" pdeprel="_"/>
  <textsem:Predicate xmi:id="667" sofa="1" begin="12" end="16" relations="770 780" frameSet="say.01"/>
  <textsem:Predicate xmi:id="674" sofa="1" begin="22" end="26" relations="717 727 737 747" frameSet="take.01"/>
  <textsem:SemanticArgument xmi:id="681" sofa="1" begin="4" end="11" relation="770" label="A0"/>
  <textsem:SemanticArgument xmi:id="687" sofa="1" begin="17" end="21" relation="717" label="A0"/>
  <textsem:SemanticArgument xmi:id="693" sofa="1" begin="22" end="26" relation="780" label="A1"/>
  <textsem:SemanticArgument xmi:id="699" sofa="1" begin="31" end="33" relation="727" label="A1"/>
  <textsem:SemanticArgument xmi:id="705" sofa="1" begin="34" end="41" relation="737" label="AM-TMP"/>
  <textsem:SemanticArgument xmi:id="711" sofa="1" begin="42" end="45" relation="747" label="AM-PRP"/>
  <textsem:SemanticRoleRelation xmi:id="717" id="0" category="A0" discoveryTechnique="0" confidence="0.0" polarity="0" uncertainty="0" conditional="false" predicate="674" argument="687"/>
  <textsem:SemanticRoleRelation xmi:id="727" id="0" category="A1" discoveryTechnique="0" confidence="0.0" polarity="0" uncertainty="0" conditional="false" predicate="674" argument="699"/>
  <textsem:SemanticRoleRelation xmi:id="737" id="0" category="AM-TMP" discoveryTechnique="0" confidence="0.0" polarity="0" uncertainty="0" conditional="false" predicate="674" argument="705"/>
  <textsem:SemanticRoleRelation xmi:id="747" id="0" category="AM-PRP" discoveryTechnique="0" confidence="0.0" polarity="0" uncertainty="0" conditional="false" predicate="674" argument="711"/>
  <textsem:SemanticRoleRelation xmi:id="770" id="0" category="A0" discoveryTechnique="0" confidence="0.0" polarity="0" uncertainty="0" conditional="false" predicate="667" argument="681"/>
  <textsem:SemanticRoleRelation xmi:id="780" id="0" category="A1" discoveryTechnique="0" confidence="0.0" polarity="0" uncertainty="0" conditional="false" predicate="667" argument="693"/>
  <cas:NonEmptyFSList xmi:id="757" head="717" tail="760"/>
  <cas:NonEmptyFSList xmi:id="760" head="727" tail="763"/>
  <cas:NonEmptyFSList xmi:id="763" head="737" tail="766"/>
  <cas:NonEmptyFSList xmi:id="766" head="747" tail="769"/>
  <cas:NonEmptyFSList xmi:id="790" head="770" tail="793"/>
  <cas:NonEmptyFSList xmi:id="793" head="780" tail="796"/>
  <cas:Sofa xmi:id="1" sofaNum="1" sofaID="_InitialView" mimeType="text" sofaString="The patient says they took 325 mg aspirin for knee pain."/>
  <refsem:UmlsConcept xmi:id="256" codingScheme="RXNORM" code="1191" score="0.0" disambiguated="false" cui="C0004057" tui="T121" preferredText="Aspirin"/>
  <refsem:UmlsConcept xmi:id="226" codingScheme="RXNORM" code="1191" score="0.0" disambiguated="false" cui="C0004057" tui="T109" preferredText="Aspirin"/>
  <refsem:UmlsConcept xmi:id="276" codingScheme="SNOMEDCT_US" code="7947003" score="0.0" disambiguated="false" cui="C0004057" tui="T121" preferredText="Aspirin"/>
  <refsem:UmlsConcept xmi:id="246" codingScheme="SNOMEDCT_US" code="7947003" score="0.0" disambiguated="false" cui="C0004057" tui="T109" preferredText="Aspirin"/>
  <refsem:UmlsConcept xmi:id="266" codingScheme="SNOMEDCT_US" code="387458008" score="0.0" disambiguated="false" cui="C0004057" tui="T121" preferredText="Aspirin"/>
  <refsem:UmlsConcept xmi:id="236" codingScheme="SNOMEDCT_US" code="387458008" score="0.0" disambiguated="false" cui="C0004057" tui="T109" preferredText="Aspirin"/>
  <refsem:UmlsConcept xmi:id="324" codingScheme="SNOMEDCT_US" code="30989003" score="0.0" disambiguated="false" cui="C0231749" tui="T033" preferredText="Knee pain"/>
  <refsem:UmlsConcept xmi:id="367" codingScheme="SNOMEDCT_US" code="22253000" score="0.0" disambiguated="false" cui="C0030193" tui="T184" preferredText="Pain"/>
  <refsem:UmlsConcept xmi:id="410" codingScheme="SNOMEDCT_US" code="284401004" score="0.0" disambiguated="false" cui="C0562271" tui="T060" preferredText="Joint Examination, Knee"/>
  <refsem:UmlsConcept xmi:id="451" codingScheme="SNOMEDCT_US" code="304679005" score="0.0" disambiguated="false" cui="C0022742" tui="T023" preferredText="Knee"/>
  <cas:EmptyFSList xmi:id="769"/>
  <cas:EmptyFSList xmi:id="796"/>
  <cas:View sofa="1" members="8 13 15 17 19 25 31 43 55 67 79 100 112 124 136 148 91 160 168 186 191 196 201 206 211 216 221 294 337 380 423 464 485 499 513 527 541 555 569 583 597 611 625 639 653 667 674 681 687 693 699 705 711 717 727 737 747 770 780 757 760 763 766 790 793"/>
</xmi:XMI>
```
That is not very helpful but let's try to understand what just happened. Let's walk through the full pipeline. Here is a visual showing
the full pipeline defined by DefaultFastPipeline.piper:
![](images/default-fast-pipeline.png)

Recall that we added the FileTreeReader CR to the beginning of the pipeline programatically. We also added the FileTreeXmiWriter CC to the end of
the pipeline programitically. In between are a series of Analysis Engines (AEs) that are added with the 'add' keyword. In short, our pipeline looks 
something like this: CR reads document -> AEs processes document -> CCs writes results. Note there is ONE CR and it is MANDATORY but there can be 
MANY AEs and CCs.

CRs, AEs, and CCs are **UIMA components** that define our NLP pipeline. They are implemented as java classes and you will understand them more
concretely later when we implement our own. But for now it is sufficient to understand that, for each document, a data structure
(also implemented as a java class) called the **Common Analysis Structure (CAS)** is passed down through the pipeline. 
It starts out empty and then the CR sets the document text and then it gets populated **UIMA types** (also java classes) 
by the components. Thus, the order of your pipeline matters because components later in the pipeline can go into the CAS 
and analyze the types that were put into it by previous components. In psuedocode, the process looks something like this:
```
instantiate empty CAS
while the CR says there are still documents to process:
  - CR sets the document text for the CAS and optionally adds types
  - AEs optionally add types to CAS
  - CCs optionally add types to CAS and serializes it somehow to an output location
  - empty the cas for the next document (this is done automatically by the UIMA framework)
```

**Interesting Note**: Notice that the CAS is merely emptied at the end of the document, not reinstantiated. Creating the CAS is expensive so 
it would be inefficient to create a separate one for each document. You shouldn't have to worry about this though since it is handled by
the **UIMA Framework**.

So, 

So, the pipeline began with the FileTreeReader CR reading in documents from our input directory. The CR is primarely responsible for:
1. 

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