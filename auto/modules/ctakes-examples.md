# ctakes-examples
> 
[Collection Readers](#Collection-Readers)  
[Annotation Engines](#Annotation-Engines)  
[Writers or Consumers](#Writers-or-Consumers)  
[Piper Files](#Piper-Files)

# Example Piper File Run in an IDE:
I'll show you step by step on how to run BigPipeline in an IDE below.

1. Find BigPipeline in the file list under ```src/user/resources/org/apache/ctakes/examples/pipeline/BigPipeline.piper ```

2. Create a configuration with the necessary parameters.

![alt text](images/piper_config_img.PNG)

3. Example parameters:
```
-i (example input folder)
org\apache\ctakes\examples\notes\annotated
--htmlOut (output)
C:\Users\ch229935\Desktop/testOutput
--key (UMLS Key)
**********
-p (The piper name you would like to run)
BigPipeline

```

---
## Collection Readers

### LetterColumnReader
<details>
<summary>Build Patient document text from columnar Letter text.</summary>

**Source class:** [```LetterColumnReader```](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/main/java/org/apache/ctakes/examples/cr/LetterColumnReader.java)  
**Source package:** ```org.apache.ctakes.examples.cr```  
**Parent class:** [```org.apache.ctakes.core.cr.AbstractFileTreeReader```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cr/AbstractFileTreeReader.java)  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|InputDirectory|Directory for all input files.|String|Yes||
|CRtoSpace|Change windows-format CR + LF character sequences to LF + <Space>.|boolean|No||
|Encoding|The character encoding used by the input files.|String|No||
|Extensions|The extensions of the files that the collection reader will read.|String[]|No|*|
|KeepCR|Keep windows-format carriage return characters at line endings.  This will only keep existing characters, it will not add them.|boolean|No||
|PatientLevel|The level in the directory hierarchy at which patient identifiers exist.Default value is 1; directly under root input directory.|int|No||
|StripQuotes|Replace document-enclosing quote characters with space characters.|boolean|No||
|WriteBanner|Write a large banner at each major step of the pipeline.|String|No|no|

</details>


---
## Annotation Engines

### BodySideFinder
<details>
<summary>Assigns Body Side to Anatomic Sites.</summary>

**Source class:** [```BodySideFinder```](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/main/java/org/apache/ctakes/examples/ae/BodySideFinder.java)  
**Source package:** ```org.apache.ctakes.examples.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  

No available configuration parameters.  

</details>


### RegexBpFinder
<details>
<summary>Detect Blood Pressure values in Vital Signs Section</summary>

**Source class:** [```RegexBpFinder```](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/main/java/org/apache/ctakes/examples/ae/RegexBpFinder.java)  
**Source package:** ```org.apache.ctakes.examples.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  

No available configuration parameters.  

</details>


---
## Writers or Consumers

### Procedure Table Writer
<details>
<summary>Writes a table of Procedure information to file, sorted by character index.</summary>

**Source class:** [```RTTableFileWriter```](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/main/java/org/apache/ctakes/examples/cc/RTTableFileWriter.java)  
**Source package:** ```org.apache.ctakes.examples.cc```  
**Parent class:** [```org.apache.ctakes.core.cc.AbstractTableFileWriter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/AbstractTableFileWriter.java)  
**Dependencies:** Document Id, Identified Annotation  
**Usables:** Document Id Prefix  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|OutputDirectory|Directory for all output files.|File|Yes||
|SubDirectory|SubDirectory for files.|String|No||
|TableType|Type of Table to write to File. Possible values are: BSV, CSV, HTML, TAB|String|No||

</details>


### TokenSpanWriter
<details>
<summary>Writes files listing base tokens and their spans in a directory tree.</summary>

**Source class:** [```TokenSpanWriter```](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/main/java/org/apache/ctakes/examples/cc/TokenSpanWriter.java)  
**Source package:** ```org.apache.ctakes.examples.cc```  
**Parent class:** [```org.apache.ctakes.core.cc.AbstractJCasFileWriter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/AbstractJCasFileWriter.java)  
**Usables:** Document Id Prefix, Base Token  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|OutputDirectory|Directory for all output files.|File|Yes||
|SubDirectory|SubDirectory for files.|String|No||

</details>


### XMI Writer (Dir Tree, Views)
<details>
<summary>Writes XMI files with full representation of input text and all extracted information per View.</summary>

**Source class:** [```FileTreeViewXmiWriter```](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/main/java/org/apache/ctakes/examples/cc/FileTreeViewXmiWriter.java)  
**Source package:** ```org.apache.ctakes.examples.cc```  
**Parent class:** [```org.apache.ctakes.core.cc.AbstractJCasFileWriter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/AbstractJCasFileWriter.java)  
**Dependencies:** Document Id  
**Usables:** Document Id Prefix  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|OutputDirectory|Directory for all output files.|File|Yes||
|SubDirectory|SubDirectory for files.|String|No||

</details>


---
## Piper Files

### Advanced Clinical To Fhir
<details>
<summary> Pipeline that has a lot of annotation engines and writes files in FHIR format.</summary>

[Advanced Clinical To Fhir](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/main/org/apache/ctakes/examples/pipeline/AdvancedClinicalToFhir.piper)  

> $\textcolor{gray}{\textsf{// Pipeline that has a lot of annotation engines and writes files in FHIR format. }}$<br>
> <br>
> $\textcolor{magenta}{\textsf{load}}$ [SectionedRelationTemporalPipeline](ctakes-temporal#Sectioned-Relation-Temporal-Pipeline)<br>
> <br>
> $\textcolor{orange}{\textsf{package}}$ $\textcolor{orange}{\textsf{org.apache.ctakes.fhir.cc}}$<br>
> <br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{WriteNlpFhir}}$= $\textcolor{violet}{\textsf{true}}$<br>
> <br>
> $\textcolor{green}{\textsf{add}}$ [FhirJsonFileWriter](ctakes-fhir.md#FHIR-JSON-File-Writer-(Dir-Tree))<br>
> <br>
</details>


### Apache Con Demo
<details>
<summary> Demo pipeline for case-sensitive dictionary lookup with custom reader.</summary>

[Apache Con Demo](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/main/org/apache/ctakes/examples/pipeline/ApacheConDemo.piper)  

> $\textcolor{gray}{\textsf{// Demo pipeline for case-sensitive dictionary lookup with custom reader. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Run using -p ApacheConDemo -i org/apache/ctakes/examples/notes/apache\\_con -o (your output directory) }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Use our simple extension of AbstractFileTreeReader. }}$<br>
> $\textcolor{teal}{\textsf{reader}}$ $\textcolor{blue}{\textsf{ApacheConDemoReader}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Load a simple token processing pipeline from another pipeline file. }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [DefaultTokenizerPipeline](ctakes-core.md#Default-Tokenizer-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add non-core annotators. }}$<br>
> $\textcolor{green}{\textsf{add}}$ [ContextDependentTokenizerAnnotator](ctakes-context-tokenizer.md#Context-Dependent-Annotator)<br>
> $\textcolor{green}{\textsf{addDescription}}$ [POSTagger](ctakes-pos-tagger#Part-of-Speech-Tagger)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add Chunkers. }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [ChunkerSubPipe](ctakes-chunker.md#Chunker-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{//load DictionarySubPipe }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Use the new case sensitive dictionary lookup. }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ $\textcolor{blue}{\textsf{cased_2020aa}}$<br>
> $\textcolor{green}{\textsf{add}}$ [CasedAnnotationFinder](ctakes-dictionary-lookup-fast.md#CasedAnnotationFinder)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add Cleartk Entity Attribute annotators. }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [AttributeCleartkSubPipe](ctakes-assertion.md#Attribute-Cleartk-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Html output }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{html.HtmlTextWriter}}$ $\textcolor{purple}{\textsf{SubDirectory}}$= $\textcolor{violet}{\textsf{HTML}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Use our simple extension of AbstractJCasFileWriter. }}$<br>
> $\textcolor{gray}{\textsf{//add ApacheConDemoWriter }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Log run time stats and completion. }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{util.log.FinishedLogger}}$<br>
</details>


### Apache Con Demo Basic
<details>
<summary> Demo pipeline with a simple custom reader, custom annotation engine and custom writer.</summary>

[Apache Con Demo Basic](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/main/org/apache/ctakes/examples/pipeline/ApacheConDemoBasic.piper)  

> $\textcolor{gray}{\textsf{// Demo pipeline with a simple custom reader, custom annotation engine and custom writer. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Run using command line parameters }}$<br>
> $\textcolor{gray}{\textsf{// -p ApacheConDemoBasic }}$<br>
> $\textcolor{gray}{\textsf{// -i org/apache/ctakes/examples/notes/apache\\_con/Patient123 }}$<br>
> $\textcolor{gray}{\textsf{// -o (your output directory) }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Use our simple extension of AbstractFileTreeReader. }}$<br>
> $\textcolor{teal}{\textsf{reader}}$ $\textcolor{blue}{\textsf{ApacheConDemoReader}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add our simple regex engine to the pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// By default finds "biopsy". }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{ApacheConDemoEngine}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add our simple regex engine to the pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// Find Imaging mentions. }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{ApacheConDemoEngine}}$ $\textcolor{purple}{\textsf{REGEX_CUI}}$= $\textcolor{violet}{\textsf{AC456}}$ $\textcolor{purple}{\textsf{REGEX}}$= $\textcolor{violet}{\textsf{"diagnostic}}$ imaging|MRI"<br>
> <br>
> $\textcolor{gray}{\textsf{// Use our simple extension of AbstractJCasFileWriter. }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{ApacheConDemoWriter}}$<br>
> <br>
> $\textcolor{green}{\textsf{add}}$ [FileTreeXmiWriter](ctakes-core.md#XMI-Writer-(Dir-Tree)) $\textcolor{purple}{\textsf{SubDirectory}}$= $\textcolor{violet}{\textsf{XMI}}$<br>
</details>


### Apache Con Demo Relation
<details>
<summary> Demo pipeline with coreference resolution and a custom writer.</summary>

[Apache Con Demo Relation](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/main/org/apache/ctakes/examples/pipeline/ApacheConDemoRelation.piper)  

> $\textcolor{gray}{\textsf{// Demo pipeline with coreference resolution and a custom writer. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// use the standard tokenizer pipeline: }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [DefaultTokenizerPipeline](ctakes-core.md#Default-Tokenizer-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Always need these ... }}$<br>
> $\textcolor{green}{\textsf{add}}$ [ContextDependentTokenizerAnnotator](ctakes-context-tokenizer.md#Context-Dependent-Annotator)<br>
> $\textcolor{green}{\textsf{add}}$ [POSTagger](ctakes-pos-tagger#Part-of-Speech-Tagger)<br>
> <br>
> $\textcolor{gray}{\textsf{// Chunkers }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [ChunkerSubPipe](ctakes-chunker.md#Chunker-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Default fast dictionary lookup }}$<br>
> $\textcolor{gray}{\textsf{//set minimumSpan=2 }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [DictionarySubPipe](ctakes-dictionary-lookup-fast.md#Dictionary-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Cleartk Entity Attributes (negation, uncertainty, etc.) }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [AttributeCleartkSubPipe](ctakes-assertion.md#Attribute-Cleartk-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Location. }}$<br>
> $\textcolor{gray}{\textsf{//add LocationOfRelationExtractorAnnotator classifierJarPath=/org/apache/ctakes/relationextractor/models/location\\_of/model.jar }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Temporal (event, time, dtr, tlink) }}$<br>
> $\textcolor{gray}{\textsf{//load TemporalSubPipe }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreferences (e.g. patient = he) }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [CorefSubPipe](ctakes-coreference.md#Coref-Sub-Pipe)<br>
> <br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{ApacheConCorefWriter}}$<br>
</details>


### Apache Con Demo Section
<details>
<summary> Demo pipeline with a custom writer.</summary>

[Apache Con Demo Section](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/main/org/apache/ctakes/examples/pipeline/ApacheConDemoSection.piper)  

> $\textcolor{gray}{\textsf{// Demo pipeline with a custom writer. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Annotate sections by known regex }}$<br>
> $\textcolor{gray}{\textsf{//add BsvRegexSectionizer }}$<br>
> $\textcolor{green}{\textsf{add}}$ [SimpleSegmentAnnotator](ctakes-core.md#Single-Sectionizer)<br>
> <br>
> $\textcolor{gray}{\textsf{//add ParagraphAnnotator }}$<br>
> <br>
> $\textcolor{gray}{\textsf{//add SentenceDetector }}$<br>
> $\textcolor{green}{\textsf{add}}$ [SentenceDetectorAnnotatorBIO](ctakes-core.md#Prose-Sentence-Detector) $\textcolor{purple}{\textsf{classifierJarPath}}$= $\textcolor{violet}{\textsf{/org/apache/ctakes/core/models/sentdetect/model.jar}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Save simple information }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{ApacheConSentenceWriter}}$<br>
</details>


### Assertion Defaults
<details>
<summary> Piper file that sets parameters for a pipeline but does not add components.</summary>

[Assertion Defaults](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/main/org/apache/ctakes/examples/pipeline/AssertionDefaults.piper)  

> $\textcolor{gray}{\textsf{// Piper file that sets parameters for a pipeline but does not add components. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Parameters for AssertionAnalysisEngine and ConceptConverterAnalysisEngine }}$<br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{assertionModelResource}}$= $\textcolor{violet}{\textsf{file:org/apache/ctakes/assertion/models/i2b2.model}}$<br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{scopeModelResource}}$= $\textcolor{violet}{\textsf{file:org/apache/ctakes/assertion/models/scope.model}}$<br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{cueModelResource}}$= $\textcolor{violet}{\textsf{file:org/apache/ctakes/assertion/models/cue.model}}$<br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{enabledFeaturesResource}}$= $\textcolor{violet}{\textsf{file:org/apache/ctakes/assertion/models/featureFile11b}}$<br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{posModelResource}}$= $\textcolor{violet}{\textsf{file:org/apache/ctakes/assertion/models/pos.model}}$<br>
</details>


### Big Pipeline
<details>
<summary>     An example pipeline that does a lot of stuff.</summary>

[Big Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/main/org/apache/ctakes/examples/pipeline/BigPipeline.piper)  

> $\textcolor{gray}{\textsf{//     An example pipeline that does a lot of stuff. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Write big "Welcome", "Starting", "Finished" Banners in log. }}$<br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{WriteBanner}}$= $\textcolor{violet}{\textsf{yes}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Advanced Tokenization: Regex sectionization, BIO Sentence Detector (lumper), Paragraphs, Lists. }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [FullTokenizerPipeline](ctakes-core.md#Full-Tokenizer-Pipeline)<br>
> $\textcolor{gray}{\textsf{// OR use the standard tokenizer pipeline: }}$<br>
> $\textcolor{gray}{\textsf{//load DefaultTokenizerPipeline }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Refined tokens, Parts of Speech. }}$<br>
> $\textcolor{green}{\textsf{add}}$ [ContextDependentTokenizerAnnotator](ctakes-context-tokenizer.md#Context-Dependent-Annotator)<br>
> $\textcolor{green}{\textsf{add}}$ [POSTagger](ctakes-pos-tagger#Part-of-Speech-Tagger)<br>
> <br>
> $\textcolor{gray}{\textsf{// Chunkers }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [ChunkerSubPipe](ctakes-chunker.md#Chunker-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Default fast dictionary lookup. }}$<br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{minimumSpan}}$= $\textcolor{violet}{\textsf{2}}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [DictionarySubPipe](ctakes-dictionary-lookup-fast.md#Dictionary-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Cleartk Entity Attributes (negation, uncertainty, etc.). }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [AttributeCleartkSubPipe](ctakes-assertion.md#Attribute-Cleartk-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Entity Relations (degree/severity, anatomical location). }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [RelationSubPipe](ctakes-relation-extractor#Relation-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Temporal (event, time, dtr, tlink). }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TemporalSubPipe](ctakes-temporal#Temporal-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreferences (e.g. patient = he). }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [CorefSubPipe](ctakes-coreference.md#Coref-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Token covered text and token span offsets.  Write bev (default) and html styles. }}$<br>
> $\textcolor{green}{\textsf{add}}$ [TokenTableFileWriter](ctakes-core.md#Token-Table-Writer) $\textcolor{purple}{\textsf{SubDirectory}}$= $\textcolor{violet}{\textsf{bsv_tokens}}$<br>
> $\textcolor{green}{\textsf{add}}$ [TokenTableFileWriter](ctakes-core.md#Token-Table-Writer) $\textcolor{purple}{\textsf{SubDirectory}}$= $\textcolor{violet}{\textsf{html_tokens}}$ $\textcolor{purple}{\textsf{TableType}}$= $\textcolor{violet}{\textsf{HTML}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Html output, write to subdirectory. }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{pretty.html.HtmlTextWriter}}$ $\textcolor{purple}{\textsf{SubDirectory}}$= $\textcolor{violet}{\textsf{html}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Text output, write to subdirectory. }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{pretty.plaintext.PrettyTextWriterFit}}$ $\textcolor{purple}{\textsf{SubDirectory}}$= $\textcolor{violet}{\textsf{text}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// primitive FHIR output, write to subdirectory }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{org.apache.ctakes.fhir.cc.FhirJsonFileWriter}}$ $\textcolor{purple}{\textsf{WriteNlpFhir}}$= $\textcolor{violet}{\textsf{true}}$ $\textcolor{purple}{\textsf{SubDirectory}}$= $\textcolor{violet}{\textsf{fhir}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Table output, write to subdirectory.  Write bsv (default), csv and html styles. }}$<br>
> $\textcolor{green}{\textsf{add}}$ [SemanticTableFileWriter](ctakes-core.md#Semantic-Table-Writer) $\textcolor{purple}{\textsf{SubDirectory}}$= $\textcolor{violet}{\textsf{bsv_table}}$<br>
> $\textcolor{green}{\textsf{add}}$ [SemanticTableFileWriter](ctakes-core.md#Semantic-Table-Writer) $\textcolor{purple}{\textsf{SubDirectory}}$= $\textcolor{violet}{\textsf{csv_table}}$ $\textcolor{purple}{\textsf{TableType}}$= $\textcolor{violet}{\textsf{CSV}}$<br>
> $\textcolor{green}{\textsf{add}}$ [SemanticTableFileWriter](ctakes-core.md#Semantic-Table-Writer) $\textcolor{purple}{\textsf{SubDirectory}}$= $\textcolor{violet}{\textsf{html_table}}$ $\textcolor{purple}{\textsf{TableType}}$= $\textcolor{violet}{\textsf{HTML}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// XMI output, write to subdirectory.  Warning: these can be very large. }}$<br>
> $\textcolor{green}{\textsf{add}}$ [FileTreeXmiWriter](ctakes-core.md#XMI-Writer-(Dir-Tree)) $\textcolor{purple}{\textsf{SubDirectory}}$= $\textcolor{violet}{\textsf{xmi}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Temporal Events and Times in Anafora format, write to subdirectory. }}$<br>
> $\textcolor{green}{\textsf{add}}$ [EventTimeAnaforaWriter](ctakes-temporal#Event-Time-Anafora-Writer) $\textcolor{purple}{\textsf{SubDirectory}}$= $\textcolor{violet}{\textsf{anafora}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Write some information about the run. }}$<br>
> $\textcolor{green}{\textsf{addLast}}$ $\textcolor{blue}{\textsf{org.apache.ctakes.core.util.log.FinishedLogger}}$<br>
</details>


### Cased2020aa
<details>
<summary> Demo pipeline for case-sensitive dictionary lookup.</summary>

[Cased2020aa](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/main/org/apache/ctakes/examples/pipeline/Cased2020aa.piper)  

> $\textcolor{gray}{\textsf{// Demo pipeline for case-sensitive dictionary lookup. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Load a simple token processing pipeline from another pipeline file }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [DefaultTokenizerPipeline](ctakes-core.md#Default-Tokenizer-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add non-core annotators }}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ [POSTagger](ctakes-pos-tagger#Part-of-Speech-Tagger)<br>
> <br>
> $\textcolor{gray}{\textsf{// New case-sensitive dictionary lookup }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ $\textcolor{blue}{\textsf{cased_2020aa_2}}$<br>
> $\textcolor{green}{\textsf{add}}$ [CasedAnnotationFinder](ctakes-dictionary-lookup-fast.md#CasedAnnotationFinder)<br>
> <br>
> $\textcolor{gray}{\textsf{// Simple writer for Demo }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{ApacheConAnnotationWriter}}$<br>
</details>


### Fhir To Output
<details>
<summary> Pipeline that simply reads a FHIR json file and writes a marked-up html file.</summary>

[Fhir To Output](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/main/org/apache/ctakes/examples/pipeline/FhirToOutput.piper)  

> $\textcolor{gray}{\textsf{// Pipeline that simply reads a FHIR json file and writes a marked-up html file. }}$<br>
> <br>
> $\textcolor{orange}{\textsf{package}}$ $\textcolor{orange}{\textsf{org.apache.ctakes.fhir.cr}}$<br>
> <br>
> $\textcolor{teal}{\textsf{reader}}$ [FhirJsonFileReader](ctakes-fhir.md#FhirJsonFileReader)<br>
> <br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{pretty.html.HtmlTextWriter}}$<br>
</details>


### Hello World
<details>
<summary> Commands and parameters to run the ctakes-examples "Hello World" pipeline.</summary>

[Hello World](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/main/org/apache/ctakes/examples/pipeline/HelloWorld.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to run the ctakes-examples "Hello World" pipeline. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Load a simple token processing pipeline from another pipeline file }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [DefaultTokenizerPipeline.piper](ctakes-core.md#Default-Tokenizer-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add non-core annotators }}$<br>
> $\textcolor{green}{\textsf{add}}$ [ContextDependentTokenizerAnnotator](ctakes-context-tokenizer.md#Context-Dependent-Annotator)<br>
> $\textcolor{gray}{\textsf{// The POSTagger has a -complex- startup, but it can create its own description to handle it }}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ [POSTagger](ctakes-pos-tagger#Part-of-Speech-Tagger)<br>
> <br>
> $\textcolor{gray}{\textsf{// add the simple Hello World Annotator }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{org.apache.ctakes.examples.ae.ExampleHelloWorldAnnotator}}$<br>
</details>


### Hello World Assert Props
<details>
<summary> Commands and parameters to run the "Hello World" pipeline with Entity Property output.</summary>

[Hello World Assert Props](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/main/org/apache/ctakes/examples/pipeline/HelloWorldAssertProps.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to run the "Hello World" pipeline with Entity Property output. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Load a simple token processing pipeline from another file }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ $\textcolor{blue}{\textsf{org/apache/ctakes/examples/pipeline/HelloWorld.piper}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Assertion engines require dependencies }}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ [ClearNLPDependencyParserAE](ctakes-dependency-parser.md#ClearNLP-Dependency-Parser)<br>
> $\textcolor{gray}{\textsf{// Add the Semantic Role Labeler parser for use by assertion }}$<br>
> $\textcolor{green}{\textsf{add}}$ [ClearNLPSemanticRoleLabelerAE](ctakes-dependency-parser.md#ClearNLP-Semantic-Role-Labeler)<br>
> <br>
> $\textcolor{gray}{\textsf{// Use the assertion mini pipeline }}$<br>
> $\textcolor{gray}{\textsf{// load parameters used by the following engines }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ $\textcolor{blue}{\textsf{org/apache/ctakes/examples/pipeline/AssertionDefaults.piper}}$<br>
> $\textcolor{gray}{\textsf{// the engines ... }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{medfacts.AssertionAnalysisEngine}}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{medfacts.ConceptConverterAnalysisEngine}}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{attributes.SubjectAttributeAnalysisEngine}}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{attributes.GenericAttributeAnalysisEngine}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Collect discovered Entity information for post-run access }}$<br>
> collectEntities<br>
</details>


### Hello World Cui
<details>
<summary> Commands and parameters to run the "Hello World" pipeline with UMLS Concept Unique Identifiers (CUI) output.</summary>

[Hello World Cui](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/main/org/apache/ctakes/examples/pipeline/HelloWorldCui.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to run the "Hello World" pipeline with UMLS Concept Unique Identifiers (CUI) output. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Load a simple token processing pipeline from another pipeline file }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ $\textcolor{blue}{\textsf{org/apache/ctakes/core/pipeline/DefaultTokenizerPipeline.piper}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add non-core annotators }}$<br>
> $\textcolor{green}{\textsf{add}}$ [ContextDependentTokenizerAnnotator](ctakes-context-tokenizer.md#Context-Dependent-Annotator)<br>
> $\textcolor{gray}{\textsf{// The POSTagger has a -complex- startup, but it can create its own description to handle it }}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ [POSTagger](ctakes-pos-tagger#Part-of-Speech-Tagger)<br>
> <br>
> $\textcolor{gray}{\textsf{// Change the umls and password parameters below }}$<br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{ctakes.umlsuser}}$= $\textcolor{violet}{\textsf{CHANGE_ME}}$ $\textcolor{purple}{\textsf{ctakes.umlspw}}$= $\textcolor{violet}{\textsf{CHANGE_ME}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Default fast dictionary lookup }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [DictionarySubPipe.piper](ctakes-dictionary-lookup-fast.md#Dictionary-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Collect discovered UMLS Concept Unique Identifiers (CUI) for post-run information }}$<br>
> collectCuis<br>
</details>


### Hello World Props
<details>
<summary> Commands and parameters to run the "Hello World" pipeline with Entity Property output</summary>

[Hello World Props](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/main/org/apache/ctakes/examples/pipeline/HelloWorldProps.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to run the "Hello World" pipeline with Entity Property output }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Load a simple token processing pipeline from another file }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ $\textcolor{blue}{\textsf{org/apache/ctakes/examples/pipeline/HelloWorld.piper}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add Named Entity Context Entity Attribute annotators }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [NeContextsSubPipe.piper](ctakes-ne-contexts.md#Ne-Contexts-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Collect discovered Entity information for post-run access }}$<br>
> collectEntities<br>
</details>


### Hello World Tk Props
<details>
<summary> Commands and parameters to run the "Hello World" pipeline with Entity Property output.</summary>

[Hello World Tk Props](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/main/org/apache/ctakes/examples/pipeline/HelloWorldTkProps.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to run the "Hello World" pipeline with Entity Property output. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Load a simple token processing pipeline from another file }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ $\textcolor{blue}{\textsf{org/apache/ctakes/examples/pipeline/HelloWorld.piper}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add Cleartk Entity Attribute annotators }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [AttributeCleartkSubPipe.piper](ctakes-assertion.md#Attribute-Cleartk-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Collect discovered Entity information for post-run access }}$<br>
> collectEntities<br>
</details>


### Pbj Sentence Printer
<details>
<summary> An example piper file that will spin up a complete pbj pipeline.</summary>

[Pbj Sentence Printer](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/main/org/apache/ctakes/examples/pipeline/PbjSentencePrinter.piper)  

> $\textcolor{gray}{\textsf{// An example piper file that will spin up a complete pbj pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{//  This piper will start the Apache Artemis broker pointed to by the -a parameter on the command line. }}$<br>
> $\textcolor{gray}{\textsf{//  It will pause for 5 seconds to allow Artemis to fully launch. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{//  This piper will then launch another instance of Apache cTAKES. }}$<br>
> $\textcolor{gray}{\textsf{//  That instance of cTAKES will run the third and final bit of the entire PBJ pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{//  This piper will then launch a python PBJ bit of the entire pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{SetJavaHome}}$= $\textcolor{violet}{\textsf{no}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{//  To run this pipeline from the command line, use the parameters: }}$<br>
> $\textcolor{gray}{\textsf{//  -p SentencePrinter }}$<br>
> $\textcolor{gray}{\textsf{//  -v \\{python environment Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{//  -a \\{Artemis Broker Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{//  -i \\{Input Document Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{//  -o \\{Output Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{//  A standard command-line option is the specification of whether or not to pip the ctakes-pbj package. }}$<br>
> $\textcolor{gray}{\textsf{//  By default ctakes-pbj will be pip ed at the beginning of a run.  You can turn this off with: }}$<br>
> $\textcolor{gray}{\textsf{//  --pipPbj no }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{//  Sets up required parameters, starts your Artemis Broker, pips the PBJ project. }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [PbjStarter](ctakes-pbj.md#Pbj-Starter)<br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// Start another instance of cTAKES, running the pipeline in StartAllExample\\_end.piper }}$<br>
> $\textcolor{gray}{\textsf{// \\$OutputDirectory will substitute the value of this cTAKES pipeline's value for OutputDirectory. }}$<br>
> $\textcolor{gray}{\textsf{// \\$ArtemisBroker will substitute the value of this cTAKES pipeline's value for ArtemisBroker. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{green}{\textsf{add}}$ [CtakesRunner](ctakes-core.md#CtakesRunner) $\textcolor{purple}{\textsf{Pipeline}}$= $\textcolor{violet}{\textsf{"-p}}$ PbjThirdStep -o $OutputDirectory -a $ArtemisBroker"<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// Start the python bit of the full pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Declare the python pipeline defining the second step in the total pipeline. }}$<br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{PbjSecondStep}}$= $\textcolor{violet}{\textsf{ctakes_pbj.examples.sentence_printer_pipeline}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// The receive and send queue names must be specified. }}$<br>
> $\textcolor{gray}{\textsf{// --receive\\_queue and -rq are equivalent, as are --send\\_queue and -sq }}$<br>
> $\textcolor{green}{\textsf{add}}$ [PythonRunner](ctakes-core.md#PythonRunner) $\textcolor{purple}{\textsf{Command}}$= $\textcolor{violet}{\textsf{"-m}}$ $PbjSecondStep --receive_queue JavaToPy --send_queue PyToJava" $\textcolor{purple}{\textsf{LogFile}}$= $\textcolor{violet}{\textsf{sentence_printer_pipeline.log}}$<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// The pipeline run by this instance of cTAKES. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Load a simple token processing pipeline from another pipeline file }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [DefaultTokenizerPipeline](ctakes-core.md#Default-Tokenizer-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Send CAS to Artemis at the specified queue.  Send stop signal when processing has finished. }}$<br>
> $\textcolor{green}{\textsf{add}}$ [PbjJmsSender](ctakes-pbj.md#PbjJmsSender) $\textcolor{purple}{\textsf{SendQueue}}$= $\textcolor{violet}{\textsf{JavaToPy}}$ $\textcolor{purple}{\textsf{SendStop}}$= $\textcolor{violet}{\textsf{yes}}$<br>
> $\textcolor{gray}{\textsf{//add PbjStompSender SendQueue=JavaToPy SendStop=yes }}$<br>
</details>


### Pbj Third Step
<details>
<summary>  This piper file just listens to a queue and saves cas information to output files.</summary>

[Pbj Third Step](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/main/org/apache/ctakes/examples/pipeline/PbjThirdStep.piper)  

> $\textcolor{gray}{\textsf{//  This piper file just listens to a queue and saves cas information to output files. }}$<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// Get cas from Artemis. }}$<br>
> $\textcolor{teal}{\textsf{reader}}$ [PbjReceiver](ctakes-pbj.md#PbjReceiver) $\textcolor{purple}{\textsf{ReceiveQueue}}$= $\textcolor{violet}{\textsf{PyToJava}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Save a nice table. }}$<br>
> $\textcolor{green}{\textsf{add}}$ [SemanticTableFileWriter](ctakes-core.md#Semantic-Table-Writer) $\textcolor{purple}{\textsf{SubDirectory}}$= $\textcolor{violet}{\textsf{table}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Save HTML. }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{pretty.html.HtmlTextWriter}}$ $\textcolor{purple}{\textsf{SubDirectory}}$= $\textcolor{violet}{\textsf{html}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Save marked text. }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{pretty.plaintext.PrettyTextWriterFit}}$ $\textcolor{purple}{\textsf{SubDirectory}}$= $\textcolor{violet}{\textsf{text}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Perform steps to stop the pbj pipeline }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [PbjStopper](ctakes-pbj.md#Pbj-Stopper)<br>
</details>


### Pbj Word Finder
<details>
<summary>  This is an example piper file that will spin up a complete pbj pipeline.</summary>

[Pbj Word Finder](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/main/org/apache/ctakes/examples/pipeline/PbjWordFinder.piper)  

> $\textcolor{gray}{\textsf{//  This is an example piper file that will spin up a complete pbj pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{//  This piper will start the Apache Artemis broker pointed to by the -a parameter on the command line. }}$<br>
> $\textcolor{gray}{\textsf{//  It will pause for 5 seconds to allow Artemis to fully launch. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{//  This piper will then launch another instance of Apache cTAKES. }}$<br>
> $\textcolor{gray}{\textsf{//  That instance of cTAKES will run the third and final bit of the entire PBJ pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{//  This piper will then launch a python PBJ bit of the entire pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{SetJavaHome}}$= $\textcolor{violet}{\textsf{no}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{//  To run this pipeline from the command line, use the parameters: }}$<br>
> $\textcolor{gray}{\textsf{//  -p WordFinder }}$<br>
> $\textcolor{gray}{\textsf{//  -v \\{python environment Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{//  -a \\{Artemis Broker Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{//  -i \\{Input Document Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{//  -o \\{Output Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{//  A standard command-line option is the specification of whether or not to pip the ctakes-pbj package. }}$<br>
> $\textcolor{gray}{\textsf{//  By default ctakes-pbj will be pip ed at the beginning of a run.  You can turn this off with: }}$<br>
> $\textcolor{gray}{\textsf{//  --pipPbj no }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{//  Sets up required parameters, starts your Artemis Broker, pips the PBJ project. }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [PbjStarter](ctakes-pbj.md#Pbj-Starter)<br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// Start another instance of cTAKES, running the pipeline in StartAllExample\\_end.piper }}$<br>
> $\textcolor{gray}{\textsf{// \\$OutputDirectory will substitute the value of this cTAKES pipeline's value for OutputDirectory. }}$<br>
> $\textcolor{gray}{\textsf{// \\$ArtemisBroker will substitute the value of this cTAKES pipeline's value for ArtemisBroker. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{green}{\textsf{add}}$ [CtakesRunner](ctakes-core.md#CtakesRunner) $\textcolor{purple}{\textsf{Pipeline}}$= $\textcolor{violet}{\textsf{"-p}}$ PbjThirdStep -o $OutputDirectory -a $ArtemisBroker"<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// Start the python bit of the full pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Declare the python pipeline defining the second step in the total pipeline. }}$<br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{PbjSecondStep}}$= $\textcolor{violet}{\textsf{ctakes_pbj.examples.word_finder_pipeline}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// The receive and send queue names must be specified. }}$<br>
> $\textcolor{gray}{\textsf{// --receive\\_queue and -rq are equivalent, as are --send\\_queue and -sq }}$<br>
> $\textcolor{green}{\textsf{add}}$ [PythonRunner](ctakes-core.md#PythonRunner) $\textcolor{purple}{\textsf{Command}}$= $\textcolor{violet}{\textsf{"-m}}$ $PbjSecondStep --receive_queue JavaToPy --send_queue PyToJava" $\textcolor{purple}{\textsf{LogFile}}$= $\textcolor{violet}{\textsf{word_finder_pipeline.log}}$<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// The pipeline run by this instance of cTAKES. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Load a simple token processing pipeline from another pipeline file }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [DefaultTokenizerPipeline](ctakes-core.md#Default-Tokenizer-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Send CAS to Artemis at the specified queue.  Send stop signal when processing has finished. }}$<br>
> $\textcolor{green}{\textsf{add}}$ [PbjJmsSender](ctakes-pbj.md#PbjJmsSender) $\textcolor{purple}{\textsf{SendQueue}}$= $\textcolor{violet}{\textsf{JavaToPy}}$ $\textcolor{purple}{\textsf{SendStop}}$= $\textcolor{violet}{\textsf{yes}}$<br>
> <br>
</details>


### Pbj Word Finder In One
<details>
<summary>  This is an example piper file that will spin up a complete pbj pipeline.</summary>

[Pbj Word Finder In One](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/main/org/apache/ctakes/examples/pipeline/PbjWordFinderInOne.piper)  

> $\textcolor{gray}{\textsf{//  This is an example piper file that will spin up a complete pbj pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{//  This piper will start the Apache Artemis broker pointed to by the -a parameter on the command line. }}$<br>
> $\textcolor{gray}{\textsf{//  It will pause for 5 seconds to allow Artemis to fully launch. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{//  This piper will then launch a python PBJ bit of the entire pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{SetJavaHome}}$= $\textcolor{violet}{\textsf{no}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{//  To run this pipeline from the command line, use the parameters: }}$<br>
> $\textcolor{gray}{\textsf{//  -p WordFinder }}$<br>
> $\textcolor{gray}{\textsf{//  -v \\{python environment Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{//  -a \\{Artemis Broker Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{//  -i \\{Input Document Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{//  -o \\{Output Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{//  A standard command-line option is the specification of whether or not to pip the ctakes-pbj package. }}$<br>
> $\textcolor{gray}{\textsf{//  By default ctakes-pbj will be pip ed at the beginning of a run.  You can turn this off with: }}$<br>
> $\textcolor{gray}{\textsf{//  --pipPbj no }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{//  Sets up required parameters, starts your Artemis Broker, pips the PBJ project. }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [PbjStarter](ctakes-pbj.md#Pbj-Starter)<br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// Start the python bit of the full pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Declare the python pipeline defining the second step in the total pipeline. }}$<br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{PbjSecondStep}}$= $\textcolor{violet}{\textsf{ctakes_pbj.examples.word_finder_pipeline}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// The receive and send queue names must be specified. }}$<br>
> $\textcolor{gray}{\textsf{// --receive\\_queue and -rq are equivalent, as are --send\\_queue and -sq }}$<br>
> $\textcolor{green}{\textsf{add}}$ [PythonRunner](ctakes-core.md#PythonRunner) $\textcolor{purple}{\textsf{Command}}$= $\textcolor{violet}{\textsf{"-m}}$ $PbjSecondStep --receive_queue JavaToPy --send_queue PyToJava"<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// The pipeline run by this instance of cTAKES.  It includes a pbj sender and receiver. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Load a simple token processing pipeline from another pipeline file }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [DefaultTokenizerPipeline](ctakes-core.md#Default-Tokenizer-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Send CAS to Artemis at the specified queue.  Send stop signal when processing has finished. }}$<br>
> $\textcolor{green}{\textsf{add}}$ [PbjJmsSender](ctakes-pbj.md#PbjJmsSender) $\textcolor{purple}{\textsf{SendQueue}}$= $\textcolor{violet}{\textsf{JavaToPy}}$ $\textcolor{purple}{\textsf{SendStop}}$= $\textcolor{violet}{\textsf{yes}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// At this point the python process should handle the cas, before sending it "back". }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Receive CAS from Artemis at the specified queue. }}$<br>
> $\textcolor{green}{\textsf{add}}$ [PbjReceiverAE](ctakes-pbj.md#PbjReceiverAE) $\textcolor{purple}{\textsf{ReceiveQueue}}$= $\textcolor{violet}{\textsf{PyToJava}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Save a nice table. }}$<br>
> $\textcolor{green}{\textsf{add}}$ [SemanticTableFileWriter](ctakes-core.md#Semantic-Table-Writer) $\textcolor{purple}{\textsf{SubDirectory}}$= $\textcolor{violet}{\textsf{table}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Save HTML. }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{pretty.html.HtmlTextWriter}}$ $\textcolor{purple}{\textsf{SubDirectory}}$= $\textcolor{violet}{\textsf{html}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Save marked text. }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{pretty.plaintext.PrettyTextWriterFit}}$ $\textcolor{purple}{\textsf{SubDirectory}}$= $\textcolor{violet}{\textsf{text}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Stop the Artemis Broker }}$<br>
> $\textcolor{green}{\textsf{add}}$ [ArtemisStopper](ctakes-pbj.md#ArtemisStopper)<br>
> <br>
</details>


### Process Dir
<details>
<summary> Commands and parameters to run the "Hello World" pipeline with Entity Property output.</summary>

[Process Dir](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/main/org/apache/ctakes/examples/pipeline/ProcessDir.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to run the "Hello World" pipeline with Entity Property output. }}$<br>
> <br>
> readFiles org/apache/ctakes/examples/notes<br>
> <br>
> $\textcolor{gray}{\textsf{// Load a simple token processing pipeline from another pipeline file }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [DefaultTokenizerPipeline.piper](ctakes-core.md#Default-Tokenizer-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add non-core annotators }}$<br>
> $\textcolor{green}{\textsf{add}}$ [ContextDependentTokenizerAnnotator](ctakes-context-tokenizer.md#Context-Dependent-Annotator)<br>
> $\textcolor{gray}{\textsf{// The POSTagger has a -complex- startup, but it can create its own description to handle it }}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ [POSTagger](ctakes-pos-tagger#Part-of-Speech-Tagger)<br>
> <br>
> $\textcolor{gray}{\textsf{//addDescription LvgAnnotator }}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ [ThreadSafeLvg](ctakes-lvg.md#Thread-Safe-LVG)<br>
> <br>
> $\textcolor{gray}{\textsf{// Default fast dictionary lookup }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [DictionarySubPipe.piper](ctakes-dictionary-lookup-fast.md#Dictionary-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add Named Entity Context Entity Attribute annotators }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [NeContextsSubPipe.piper](ctakes-ne-contexts.md#Ne-Contexts-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Collect discovered Entity information for post-run access }}$<br>
> collectEntities<br>
</details>


### Sentence Printer
<details>
<summary>This is an example piper file that will spin up a complete pbj pipeline.</summary>

[Sentence Printer](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/main/org/apache/ctakes/examples/pipeline/SentencePrinter.piper)  

> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{gray}{\textsf{\\#  This is an example piper file that will spin up a complete pbj pipeline. }}$<br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{gray}{\textsf{\\#  This piper will start the Apache Artemis broker pointed to by the -a parameter on the command line. }}$<br>
> $\textcolor{gray}{\textsf{\\#  It will pause for 5 seconds to allow Artemis to fully launch. }}$<br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{gray}{\textsf{\\#  This piper will then launch another instance of Apache cTAKES. }}$<br>
> $\textcolor{gray}{\textsf{\\#  That instance of cTAKES will run the third and final bit of the entire PBJ pipeline. }}$<br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{gray}{\textsf{\\#  This piper will then launch a python PBJ bit of the entire pipeline. }}$<br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{SetJavaHome}}$= $\textcolor{violet}{\textsf{no}}$<br>
> <br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{gray}{\textsf{\\#  To run this pipeline from the command line, use the parameters: }}$<br>
> $\textcolor{gray}{\textsf{\\#  -p SentencePrinter }}$<br>
> $\textcolor{gray}{\textsf{\\#  -v \\{python environment Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{\\#  -a \\{Artemis Broker Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{\\#  -i \\{Input Document Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{\\#  -o \\{Output Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{gray}{\textsf{\\#  A standard command-line option is the specification of whether or not to pip the ctakes-pbj package. }}$<br>
> $\textcolor{gray}{\textsf{\\#  By default ctakes-pbj will be pip ed at the beginning of a run.  You can turn this off with: }}$<br>
> $\textcolor{gray}{\textsf{\\#  --pipPbj no }}$<br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> <br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{ForceExit}}$= $\textcolor{violet}{\textsf{no}}$<br>
> $\textcolor{gray}{\textsf{//  Sets up required parameters, starts your Artemis Broker, pips the PBJ project. }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [PbjStarter](ctakes-pbj.md#Pbj-Starter)<br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// Start another instance of cTAKES, running the pipeline in StartAllExample\\_end.piper }}$<br>
> $\textcolor{gray}{\textsf{// \\$OutputDirectory will substitute the value of this cTAKES pipeline's value for OutputDirectory. }}$<br>
> $\textcolor{gray}{\textsf{// \\$ArtemisBroker will substitute the value of this cTAKES pipeline's value for ArtemisBroker. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{green}{\textsf{add}}$ [CtakesRunner](ctakes-core.md#CtakesRunner) $\textcolor{purple}{\textsf{Pipeline}}$= $\textcolor{violet}{\textsf{"-p}}$ PbjThirdStep -o $OutputDirectory -a $ArtemisBroker"<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// Start the python bit of the full pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Declare the python pipeline defining the second step in the total pipeline. }}$<br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{PbjSecondStep}}$= $\textcolor{violet}{\textsf{ctakes_pbj.examples.sentence_printer_pipeline}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// The receive and send queue names must be specified. }}$<br>
> $\textcolor{gray}{\textsf{// --receive\\_queue and -rq are equivalent, as are --send\\_queue and -sq }}$<br>
> $\textcolor{green}{\textsf{add}}$ [PythonRunner](ctakes-core.md#PythonRunner) $\textcolor{purple}{\textsf{Command}}$= $\textcolor{violet}{\textsf{"-m}}$ $PbjSecondStep --receive_queue JavaToPy --send_queue PyToJava" $\textcolor{purple}{\textsf{LogFile}}$= $\textcolor{violet}{\textsf{sentence_printer_pipeline.log}}$<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// The pipeline run by this instance of cTAKES. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Load a simple token processing pipeline from another pipeline file }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [DefaultTokenizerPipeline](ctakes-core.md#Default-Tokenizer-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Send CAS to Artemis at the specified queue.  Send stop signal when processing has finished. }}$<br>
> $\textcolor{green}{\textsf{add}}$ [PbjJmsSender](ctakes-pbj.md#PbjJmsSender) $\textcolor{purple}{\textsf{SendQueue}}$= $\textcolor{violet}{\textsf{JavaToPy}}$ $\textcolor{purple}{\textsf{SendStop}}$= $\textcolor{violet}{\textsf{yes}}$<br>
</details>


### Thread Safe Full Pipeline
<details>
<summary> Pipeline for: sections, paragraphs, sentences, lists, entities and attributes, relations, temporal info, coreferences.</summary>

[Thread Safe Full Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/main/org/apache/ctakes/examples/pipeline/ThreadSafeFullPipeline.piper)  

> $\textcolor{gray}{\textsf{// Pipeline for: sections, paragraphs, sentences, lists, entities and attributes, relations, temporal info, coreferences. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// set the thread count }}$<br>
> threads 3<br>
> <br>
> $\textcolor{gray}{\textsf{// Advanced Tokenization: Regex sectionization, BIO Sentence Detector (lumper), Paragraphs, Lists }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsFullTokenizerPipeline](ctakes-core.md#Ts-Full-Tokenizer-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Always need these ... }}$<br>
> $\textcolor{green}{\textsf{add}}$ [ContextDependentTokenizerAnnotator](ctakes-context-tokenizer.md#Context-Dependent-Annotator)<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafePosTagger}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Chunkers }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsChunkerSubPipe](ctakes-chunker.md#Ts-Chunker-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Default fast dictionary lookup }}$<br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{minimumSpan}}$= $\textcolor{violet}{\textsf{2}}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsDictionarySubPipe](ctakes-dictionary-lookup-fast.md#Ts-Dictionary-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Cleartk Entity Attributes (negation, uncertainty, etc.) }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsAttributeCleartkSubPipe](ctakes-assertion.md#Ts-Attribute-Cleartk-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Entity Relations (degree/severity, anatomical location) }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsRelationSubPipe](ctakes-relation-extractor#Ts-Relation-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Temporal (event, time, dtr, tlink) }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsTemporalSubPipe](ctakes-temporal#Ts-Temporal-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreferences (e.g. patient = he) }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsCorefSubPipe](ctakes-coreference.md#Ts-Coref-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Html output }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{pretty.html.HtmlTextWriter}}$<br>
> <br>
</details>


### Word Finder
<details>
<summary>This is an example piper file that will spin up a complete pbj pipeline.</summary>

[Word Finder](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/main/org/apache/ctakes/examples/pipeline/WordFinder.piper)  

> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{gray}{\textsf{\\#  This is an example piper file that will spin up a complete pbj pipeline. }}$<br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{gray}{\textsf{\\#  This piper will start the Apache Artemis broker pointed to by the -a parameter on the command line. }}$<br>
> $\textcolor{gray}{\textsf{\\#  It will pause for 5 seconds to allow Artemis to fully launch. }}$<br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{gray}{\textsf{\\#  This piper will then launch another instance of Apache cTAKES. }}$<br>
> $\textcolor{gray}{\textsf{\\#  That instance of cTAKES will run the third and final bit of the entire PBJ pipeline. }}$<br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{gray}{\textsf{\\#  This piper will then launch a python PBJ bit of the entire pipeline. }}$<br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{SetJavaHome}}$= $\textcolor{violet}{\textsf{no}}$<br>
> <br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{gray}{\textsf{\\#  To run this pipeline from the command line, use the parameters: }}$<br>
> $\textcolor{gray}{\textsf{\\#  -p WordFinder }}$<br>
> $\textcolor{gray}{\textsf{\\#  -v \\{python environment Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{\\#  -a \\{Artemis Broker Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{\\#  -i \\{Input Document Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{\\#  -o \\{Output Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{gray}{\textsf{\\#  A standard command-line option is the specification of whether or not to pip the ctakes-pbj package. }}$<br>
> $\textcolor{gray}{\textsf{\\#  By default ctakes-pbj will be pip ed at the beginning of a run.  You can turn this off with: }}$<br>
> $\textcolor{gray}{\textsf{\\#  --pipPbj no }}$<br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> <br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{ForceExit}}$= $\textcolor{violet}{\textsf{no}}$<br>
> $\textcolor{gray}{\textsf{//  Sets up required parameters, starts your Artemis Broker, pips the PBJ project. }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [PbjStarter](ctakes-pbj.md#Pbj-Starter)<br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// Start another instance of cTAKES, running the pipeline in StartAllExample\\_end.piper }}$<br>
> $\textcolor{gray}{\textsf{// \\$OutputDirectory will substitute the value of this cTAKES pipeline's value for OutputDirectory. }}$<br>
> $\textcolor{gray}{\textsf{// \\$ArtemisBroker will substitute the value of this cTAKES pipeline's value for ArtemisBroker. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{green}{\textsf{add}}$ [CtakesRunner](ctakes-core.md#CtakesRunner) $\textcolor{purple}{\textsf{Pipeline}}$= $\textcolor{violet}{\textsf{"-p}}$ PbjThirdStep -o $OutputDirectory -a $ArtemisBroker"<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// Start the python bit of the full pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Declare the python pipeline defining the second step in the total pipeline. }}$<br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{PbjSecondStep}}$= $\textcolor{violet}{\textsf{ctakes_pbj.examples.word_finder_pipeline}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// There is a fixed order to queue specification in python pipelines. }}$<br>
> $\textcolor{gray}{\textsf{// The incoming (receiver) queue is named first, the outgoing (sender) queue is named second. }}$<br>
> $\textcolor{green}{\textsf{add}}$ [PythonRunner](ctakes-core.md#PythonRunner) $\textcolor{purple}{\textsf{Command}}$= $\textcolor{violet}{\textsf{"-m}}$ $PbjSecondStep --receive_queue JavaToPy --send_queue PyToJava" $\textcolor{purple}{\textsf{LogFile}}$= $\textcolor{violet}{\textsf{word_finder_pipeline.log}}$<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// The pipeline run by this instance of cTAKES. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Load a simple token processing pipeline from another pipeline file }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [DefaultTokenizerPipeline](ctakes-core.md#Default-Tokenizer-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Send CAS to Artemis at the specified queue.  Send stop signal when processing has finished. }}$<br>
> $\textcolor{green}{\textsf{add}}$ [PbjJmsSender](ctakes-pbj.md#PbjJmsSender) $\textcolor{purple}{\textsf{SendQueue}}$= $\textcolor{violet}{\textsf{JavaToPy}}$ $\textcolor{purple}{\textsf{SendStop}}$= $\textcolor{violet}{\textsf{yes}}$<br>
> <br>
</details>


### Word Finder In One
<details>
<summary>This is an example piper file that will spin up a complete pbj pipeline.</summary>

[Word Finder In One](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/main/org/apache/ctakes/examples/pipeline/WordFinderInOne.piper)  

> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{gray}{\textsf{\\#  This is an example piper file that will spin up a complete pbj pipeline. }}$<br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{gray}{\textsf{\\#  This piper will start the Apache Artemis broker pointed to by the -a parameter on the command line. }}$<br>
> $\textcolor{gray}{\textsf{\\#  It will pause for 5 seconds to allow Artemis to fully launch. }}$<br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{gray}{\textsf{\\#  This piper will then launch a python PBJ bit of the entire pipeline. }}$<br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{SetJavaHome}}$= $\textcolor{violet}{\textsf{no}}$<br>
> <br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{gray}{\textsf{\\#  To run this pipeline from the command line, use the parameters: }}$<br>
> $\textcolor{gray}{\textsf{\\#  -p WordFinder }}$<br>
> $\textcolor{gray}{\textsf{\\#  -v \\{python environment Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{\\#  -a \\{Artemis Broker Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{\\#  -i \\{Input Document Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{\\#  -o \\{Output Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{gray}{\textsf{\\#  A standard command-line option is the specification of whether or not to pip the ctakes-pbj package. }}$<br>
> $\textcolor{gray}{\textsf{\\#  By default ctakes-pbj will be pip ed at the beginning of a run.  You can turn this off with: }}$<br>
> $\textcolor{gray}{\textsf{\\#  --pipPbj no }}$<br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{//  Sets up required parameters, starts your Artemis Broker, pips the PBJ project. }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [PbjStarter](ctakes-pbj.md#Pbj-Starter)<br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// Start the python bit of the full pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Declare the python pipeline defining the second step in the total pipeline. }}$<br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{PbjSecondStep}}$= $\textcolor{violet}{\textsf{ctakes_pbj.examples.word_finder_pipeline}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// There is a fixed order to queue specification in python pipelines. }}$<br>
> $\textcolor{gray}{\textsf{// The incoming (receiver) queue is named first, the outgoing (sender) queue is named second. }}$<br>
> $\textcolor{green}{\textsf{add}}$ [PythonRunner](ctakes-core.md#PythonRunner) $\textcolor{purple}{\textsf{Command}}$= $\textcolor{violet}{\textsf{"-m}}$ $PbjSecondStep --receive_queue JavaToPy --send_queue PyToJava"<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// The pipeline run by this instance of cTAKES.  It includes a pbj sender and receiver. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Load a simple token processing pipeline from another pipeline file }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [DefaultTokenizerPipeline](ctakes-core.md#Default-Tokenizer-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Send CAS to Artemis at the specified queue.  Send stop signal when processing has finished. }}$<br>
> $\textcolor{green}{\textsf{add}}$ [PbjJmsSender](ctakes-pbj.md#PbjJmsSender) $\textcolor{purple}{\textsf{SendQueue}}$= $\textcolor{violet}{\textsf{JavaToPy}}$ $\textcolor{purple}{\textsf{SendStop}}$= $\textcolor{violet}{\textsf{yes}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// At this point the python process should handle the cas, before sending it "back". }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Receive CAS from Artemis at the specified queue. }}$<br>
> $\textcolor{green}{\textsf{add}}$ [PbjReceiverAE](ctakes-pbj.md#PbjReceiverAE) $\textcolor{purple}{\textsf{ReceiveQueue}}$= $\textcolor{violet}{\textsf{PyToJava}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Save a nice table. }}$<br>
> $\textcolor{green}{\textsf{add}}$ [SemanticTableFileWriter](ctakes-core.md#Semantic-Table-Writer) $\textcolor{purple}{\textsf{SubDirectory}}$= $\textcolor{violet}{\textsf{table}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Save HTML. }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{pretty.html.HtmlTextWriter}}$ $\textcolor{purple}{\textsf{SubDirectory}}$= $\textcolor{violet}{\textsf{html}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Save marked text. }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{pretty.plaintext.PrettyTextWriterFit}}$ $\textcolor{purple}{\textsf{SubDirectory}}$= $\textcolor{violet}{\textsf{text}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Stop the Artemis Broker }}$<br>
> $\textcolor{green}{\textsf{add}}$ [ArtemisStopper](ctakes-pbj.md#ArtemisStopper)<br>
> <br>
</details>


### Xmi To Pretty
<details>
<summary> Pipeline with an XMI reader component to feed ctakes XMI files as input instead of plain text files.</summary>

[Xmi To Pretty](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/main/org/apache/ctakes/examples/pipeline/XmiToPretty.piper)  

> $\textcolor{gray}{\textsf{// Pipeline with an XMI reader component to feed ctakes XMI files as input instead of plain text files. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Read XMI File using -i from the command line to specify input file }}$<br>
> $\textcolor{teal}{\textsf{reader}}$ [XmiTreeReader](ctakes-core.md#XMI-Tree-Reader)<br>
> <br>
> $\textcolor{gray}{\textsf{// Write html }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{html.HtmlTextWriter}}$ $\textcolor{purple}{\textsf{SubDirectory}}$= $\textcolor{violet}{\textsf{HTML}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// write -marked- plaintext }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{pretty.plaintext.PrettyTextWriterFit}}$ $\textcolor{purple}{\textsf{SubDirectory}}$= $\textcolor{violet}{\textsf{TEXT}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// write property list }}$<br>
> $\textcolor{gray}{\textsf{//add property.plaintext.PropertyTextWriterFit }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Writes a list of Semantic information about discovered annotations to files. }}$<br>
> $\textcolor{green}{\textsf{add}}$ [SemanticTableFileWriter](ctakes-core.md#Semantic-Table-Writer) $\textcolor{purple}{\textsf{SubDirectory}}$= $\textcolor{violet}{\textsf{TUI}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Announce completion }}$<br>
> $\textcolor{green}{\textsf{addLast}}$ $\textcolor{blue}{\textsf{util.log.FinishedLogger}}$<br>
</details>


