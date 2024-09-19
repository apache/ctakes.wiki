# ctakes-relation-extractor
> 

The relation extractor is designed to annotation relations between certain Event, Entity and Modifier annotations.  
There are currently models trained for detecting body site and severity using machine learning with a model trained on manually annotated clinical data.

> 
[Piper Files](#Piper-Files)


---
## Piper Files

### Default Relation Pipeline
<details>
<summary> Clinical Pipeline with degree-of and location-of relations.</summary>

[Default Relation Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/user/resources/org/apache/ctakes/relation/extractor/pipeline/DefaultRelationPipeline.piper)  

> $\textcolor{gray}{\textsf{// Clinical Pipeline with degree-of and location-of relations. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Default Clinical Pipeline }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [DefaultFastPipeline](ctakes-clinical-pipeline#Default-Fast-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// degree-of, relation-of }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [RelationSubPipe](ctakes-relation-extractor#Relation-Sub-Pipe)<br>
</details>


### Relation Sub Pipe
<details>
<summary> Commands and parameters to create a default relation extraction sub-pipeline.</summary>

[Relation Sub Pipe](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/user/resources/org/apache/ctakes/relation/extractor/pipeline/RelationSubPipe.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a default relation extraction sub-pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// This is not a full pipeline. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Modifiers. Use addLogged to log start and finish of processing.  There aren't default models, so set specifically }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{ModifierExtractorAnnotator}}$ $\textcolor{purple}{\textsf{classifierJarPath}}$= $\textcolor{violet}{\textsf{/org/apache/ctakes/relation/extractor/models/modifier_extractor/model.jar}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Degree of severity, etc. }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{DegreeOfRelationExtractorAnnotator}}$ $\textcolor{purple}{\textsf{classifierJarPath}}$= $\textcolor{violet}{\textsf{/org/apache/ctakes/relation/extractor/models/degree_of/model.jar}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Location. }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{LocationOfRelationExtractorAnnotator}}$ $\textcolor{purple}{\textsf{classifierJarPath}}$= $\textcolor{violet}{\textsf{/org/apache/ctakes/relation/extractor/models/location_of/model.jar}}$<br>
</details>


### Sectioned Relation Pipeline
<details>
<summary> Clinical Pipeline with section, paragraph and list detection and degree-of and location-of relations</summary>

[Sectioned Relation Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/user/resources/org/apache/ctakes/relation/extractor/pipeline/SectionedRelationPipeline.piper)  

> $\textcolor{gray}{\textsf{// Clinical Pipeline with section, paragraph and list detection and degree-of and location-of relations }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Default Clinical Pipeline with section, paragraph and list detection }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [SectionedFastPipeline](ctakes-clinical-pipeline#Sectioned-Fast-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// degree-of, relation-of }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [RelationSubPipe](ctakes-relation-extractor#Relation-Sub-Pipe)<br>
</details>


### Ts Default Relation Pipeline
<details>
<summary> Thread Safe Default Clinical Pipeline with degree-of and location-of relations</summary>

[Ts Default Relation Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/user/resources/org/apache/ctakes/relation/extractor/pipeline/TsDefaultRelationPipeline.piper)  

> $\textcolor{gray}{\textsf{// Thread Safe Default Clinical Pipeline with degree-of and location-of relations }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Default Clinical Pipeline }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsDefaultFastPipeline](ctakes-clinical-pipeline#Ts-Default-Fast-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// degree-of, relation-of }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsRelationSubPipe](ctakes-relation-extractor#Ts-Relation-Sub-Pipe)<br>
</details>


### Ts Relation Sub Pipe
<details>
<summary> Commands and parameters to create a relation extraction sub-pipeline.</summary>

[Ts Relation Sub Pipe](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/user/resources/org/apache/ctakes/relation/extractor/pipeline/TsRelationSubPipe.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a relation extraction sub-pipeline. }}$<br>
> $\textcolor{gray}{\textsf{//  This is not a full pipeline. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Modifiers. Use addLogged to log start and finish of processing.  There aren't default models, so set specifically }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeModifierExtractor}}$ $\textcolor{purple}{\textsf{classifierJarPath}}$= $\textcolor{violet}{\textsf{/org/apache/ctakes/relation/extractor/models/modifier_extractor/model.jar}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Degree of severity, etc. }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeDegreeExtractor}}$ $\textcolor{purple}{\textsf{classifierJarPath}}$= $\textcolor{violet}{\textsf{/org/apache/ctakes/relation/extractor/models/degree_of/model.jar}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Location. }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeLocationExtractor}}$ $\textcolor{purple}{\textsf{classifierJarPath}}$= $\textcolor{violet}{\textsf{/org/apache/ctakes/relation/extractor/models/location_of/model.jar}}$<br>
</details>


### Ts Sectioned Relation Pipeline
<details>
<summary> Thread Safe Clinical Pipeline with section, paragraph and list detection and degree-of and location-of relations.</summary>

[Ts Sectioned Relation Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/user/resources/org/apache/ctakes/relation/extractor/pipeline/TsSectionedRelationPipeline.piper)  

> $\textcolor{gray}{\textsf{// Thread Safe Clinical Pipeline with section, paragraph and list detection and degree-of and location-of relations. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Default Clinical Pipeline with section, paragraph and list detection }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsSectionedFastPipeline](ctakes-clinical-pipeline#Ts-Sectioned-Fast-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// degree-of, relation-of }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsRelationSubPipe](ctakes-relation-extractor#Ts-Relation-Sub-Pipe)<br>
</details>


