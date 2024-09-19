# ctakes-assertion
> 

The assertion annotators provide a mechanism for examining and documenting the real-world implications for annotations in text.  
For example, one might assume that a mention of "diabetes" in text implies that patient has diabetes.
However, the assertion module will consider whether a named entity or event is negated, uncertain,
used in a generic way, or in the context of a person's history.
Additionally, the subject of the statement may be someone other than the patient
(e.g., the patient's father, for "father has hx of diabetes").
Each of these attributes illustrate how the "assertion" value of a named entity might be marked.  
The annotators set the value of their attribute using constants in
```org.apache.ctakes.typesystem.type.constants.CONST```

> 
[Piper Files](#Piper-Files)


---
## Piper Files

### Assertion Sub Pipe
<details>
<summary> Commands and parameters to create a default entity attributes processing sub-pipeline.</summary>

[Assertion Sub Pipe](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/user/resources/org/apache/ctakes/assertion/pipeline/AssertionSubPipe.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a default entity attributes processing sub-pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// This is not a full pipeline. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add the Dependency parser for use by assertion }}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{ClearNLPDependencyParserAE}}$<br>
> $\textcolor{gray}{\textsf{// Add the Semantic Role Labeler parser for use by assertion }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{ClearNLPSemanticRoleLabelerAE}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add the assertion packages for class lookups }}$<br>
> $\textcolor{orange}{\textsf{package}}$ $\textcolor{orange}{\textsf{org.apache.ctakes.assertion.medfacts}}$<br>
> $\textcolor{orange}{\textsf{package}}$ $\textcolor{orange}{\textsf{org.apache.ctakes.assertion.attributes}}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{ConceptConverterAnalysisEngine}}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{AssertionAnalysisEngineFit}}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{GenericAttributeAnalysisEngine}}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{SubjectAttributeAnalysisEngine}}$<br>
</details>


### Attribute Cleartk Sub Pipe
<details>
<summary> Commands and parameters to create a default entity attributes processing sub-pipeline.</summary>

[Attribute Cleartk Sub Pipe](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/user/resources/org/apache/ctakes/assertion/pipeline/AttributeCleartkSubPipe.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a default entity attributes processing sub-pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// This is not a full pipeline. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add the Dependency parser for use by SubjectCleartkAnalysisEngine. }}$<br>
> $\textcolor{gray}{\textsf{//   If you remove the Subject annotator you might be able to remove the dependency parser. }}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{ClearNLPDependencyParserAE}}$<br>
> $\textcolor{gray}{\textsf{// Add the Semantic Role Labeler parser for use by cleartk. }}$<br>
> $\textcolor{gray}{\textsf{// Not necessary for assertion anymore, but it is used for temporal, coref, and others so be careful removing this. }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{ClearNLPSemanticRoleLabelerAE}}$<br>
> <br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{PolarityCleartkAnalysisEngine}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{UncertaintyCleartkAnalysisEngine}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{HistoryCleartkAnalysisEngine}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{ConditionalCleartkAnalysisEngine}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{GenericCleartkAnalysisEngine}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{SubjectCleartkAnalysisEngine}}$<br>
</details>


### Ts Attribute Cleartk Sub Pipe
<details>
<summary> Commands and parameters to create a thread-safe default entity attributes processing sub-pipeline.</summary>

[Ts Attribute Cleartk Sub Pipe](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/user/resources/org/apache/ctakes/assertion/pipeline/TsAttributeCleartkSubPipe.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a thread-safe default entity attributes processing sub-pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// This is not a full pipeline. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add the Dependency parser for use by cleartk }}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeClearNlpDepParser}}$<br>
> $\textcolor{gray}{\textsf{// Add the Semantic Role Labeler parser for use by cleartk }}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeClearNlpSemRoleLabeler}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add the cleartk package for cleartk class lookups }}$<br>
> $\textcolor{orange}{\textsf{package}}$ $\textcolor{orange}{\textsf{org.apache.ctakes.assertion.medfacts.cleartk}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add the cleartk attribute engines, logging for them as a block }}$<br>
> $\textcolor{green}{\textsf{add}}$ [StartFinishLogger](ctakes-core#Start-or-Finish-Logger) $\textcolor{purple}{\textsf{LOGGER_NAME}}$= $\textcolor{violet}{\textsf{CleartkAnalysisEngine}}$ $\textcolor{purple}{\textsf{LOGGER_TASK}}$= $\textcolor{violet}{\textsf{"Assigning}}$ Attributes" $\textcolor{purple}{\textsf{IS_START}}$= $\textcolor{violet}{\textsf{true}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{PolarityCleartkAnalysisEngine}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{UncertaintyCleartkAnalysisEngine}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{HistoryCleartkAnalysisEngine}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{ConditionalCleartkAnalysisEngine}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{GenericCleartkAnalysisEngine}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{SubjectCleartkAnalysisEngine}}$<br>
> $\textcolor{green}{\textsf{add}}$ [StartFinishLogger](ctakes-core#Start-or-Finish-Logger) $\textcolor{purple}{\textsf{LOGGER_NAME}}$= $\textcolor{violet}{\textsf{CleartkAnalysisEngine}}$ $\textcolor{purple}{\textsf{LOGGER_TASK}}$= $\textcolor{violet}{\textsf{"Assigning}}$ Attributes"<br>
</details>


### Windowed Attribute Cleartk Sub Pipe
<details>
<summary> Commands and parameters to create a default entity attributes processing sub-pipeline for large files.  This is not a full pipeline.</summary>

[Windowed Attribute Cleartk Sub Pipe](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/user/resources/org/apache/ctakes/assertion/pipeline/WindowedAttributeCleartkSubPipe.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a default entity attributes processing sub-pipeline for large files.  This is not a full pipeline. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add the Dependency parser for use by cleartk }}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{ClearNLPDependencyParserAE}}$<br>
> $\textcolor{gray}{\textsf{// Add the Semantic Role Labeler parser for use by cleartk }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{ClearNLPSemanticRoleLabelerAE}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add the cleartk package for cleartk class lookups }}$<br>
> $\textcolor{orange}{\textsf{package}}$ $\textcolor{orange}{\textsf{org.apache.ctakes.assertion.medfacts.cleartk}}$<br>
> $\textcolor{orange}{\textsf{package}}$ $\textcolor{orange}{\textsf{org.apache.ctakes.assertion.medfacts.cleartk.windowed}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add the cleartk attribute engines, logging for them as a block }}$<br>
> $\textcolor{green}{\textsf{add}}$ [StartFinishLogger](ctakes-core#Start-or-Finish-Logger) $\textcolor{purple}{\textsf{LOGGER_NAME}}$= $\textcolor{violet}{\textsf{CleartkAnalysisEngine}}$ $\textcolor{purple}{\textsf{LOGGER_TASK}}$= $\textcolor{violet}{\textsf{"Assigning}}$ Attributes" $\textcolor{purple}{\textsf{IS_START}}$= $\textcolor{violet}{\textsf{true}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{PolarityCleartkAnalysisEngineWindowed}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{UncertaintyCleartkAnalysisEngineWindowed}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{HistoryCleartkAnalysisEngineWindowed}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{ConditionalCleartkAnalysisEngineWindowed}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{GenericCleartkAnalysisEngineWindowed}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{SubjectCleartkAnalysisEngineWindowed}}$<br>
> $\textcolor{green}{\textsf{add}}$ [StartFinishLogger](ctakes-core#Start-or-Finish-Logger) $\textcolor{purple}{\textsf{LOGGER_NAME}}$= $\textcolor{violet}{\textsf{CleartkAnalysisEngine}}$ $\textcolor{purple}{\textsf{LOGGER_TASK}}$= $\textcolor{violet}{\textsf{"Assigning}}$ Attributes"<br>
</details>


