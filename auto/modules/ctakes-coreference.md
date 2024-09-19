# ctakes-coreference
> 

Performs coreference resolution for several types of coreference, excluding person mentions and some rare pronouns.

Most basically, the output of this module will be several data types added to 
the CAS representing the output of the system.  These types are as follows:

Markable - Subtyped into NEMarkable (Named entities), PronounMarkable (pronouns),
and DemMarkable (certain demonstrative and relative pronouns), these are automatically
discovered and taken as input to the coreference resolution algorithm.  These are types
required above the SHARP types for entities due to some special considerations with
span differences and differing type inheritances.

CoreferenceRelation - A type containing two Markables that are believed to
co-refer.  A CoreferenceRelation has two arguments of type RelationArgument,
with a role field containing a value of either "anaphor" or "antecedent."  There
is also an "argument" field which contains the Markable fulfilling the role.

CollectionTextRelation - A linked list containing chains of Annotations that the classifier
says refer to the same entity.  This is derived from the set of CoreferenceRelation
elements described above.  It contains a list of UIMA type NonEmptyFSList, as well
as a size field.  For singletons there are lists of length 1.  For actual chains
the size will be different, and each node in the list is of type NonEmptyFSList.
That type has a head and tail field.  The head points to the data for the node,
which is a Markable, and the tail points to the next element in the list, or
to a node of type EmptyFSList when the chain is complete.






> 
[Piper Files](#Piper-Files)


---
## Piper Files

### Coref Sub Pipe
<details>
<summary> Commands and parameters to create a default coreference processing sub-pipeline.</summary>

[Coref Sub Pipe](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/CorefSubPipe.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a default coreference processing sub-pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// This is not a full pipeline. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// A Dependency Parser is necessary, but is usually added for assertion so don't add one here }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Constituency Parser adds Terminal Treebank Nodes, needed to create Markables }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{ConstituencyParser}}$<br>
> <br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{DeterministicMarkableAnnotator}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{MarkableSalienceAnnotator}}$ /org/apache/ctakes/temporal/models/salience/model.jar<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{MentionClusterCoreferenceAnnotator}}$ /org/apache/ctakes/coreference/models/mention-cluster/model.jar<br>
</details>


### Default Advanced Pipeline
<details>
<summary> Pipeline with degree-of and location-of relations, events, times, temporal relations, document creation time relations and coreferences.</summary>

[Default Advanced Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/DefaultAdvancedPipeline.piper)  

> $\textcolor{gray}{\textsf{// Pipeline with degree-of and location-of relations, events, times, temporal relations, document creation time relations and coreferences. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Default Relation and Temporal pipeline }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [DefaultRelationTemporalPipeline](ctakes-temporal#Default-Relation-Temporal-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [CorefSubPipe](ctakes-coreference#Coref-Sub-Pipe)<br>
</details>


### Default Coref Pipeline
<details>
<summary> Pipeline with  coreference resolution.</summary>

[Default Coref Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/DefaultCorefPipeline.piper)  

> $\textcolor{gray}{\textsf{// Pipeline with  coreference resolution. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Pipeline }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [DefaultFastPipeline](ctakes-clinical-pipeline#Default-Fast-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [CorefSubPipe](ctakes-coreference#Coref-Sub-Pipe)<br>
</details>


### Default Relation Coref Pipeline
<details>
<summary> Pipeline with degree-of and location-of relations and coreference resolution.</summary>

[Default Relation Coref Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/DefaultRelationCorefPipeline.piper)  

> $\textcolor{gray}{\textsf{// Pipeline with degree-of and location-of relations and coreference resolution. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Pipeline with degree-of and location-of relations }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [DefaultRelationPipeline](ctakes-relation-extractor#Default-Relation-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [CorefSubPipe](ctakes-coreference#Coref-Sub-Pipe)<br>
</details>


### Default Temporal Coref Pipeline
<details>
<summary> Pipeline with events, times, temporal relations, document creation time relations and coreferences.</summary>

[Default Temporal Coref Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/DefaultTemporalCorefPipeline.piper)  

> $\textcolor{gray}{\textsf{// Pipeline with events, times, temporal relations, document creation time relations and coreferences. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Default Temporal pipeline }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [DefaultTemporalPipeline](ctakes-temporal#Default-Temporal-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [CorefSubPipe](ctakes-coreference#Coref-Sub-Pipe)<br>
</details>


### Sectioned Advanced Pipeline
<details>
<summary> Pipeline with section, paragraph and list detection, degree-of and location-of relations ...</summary>

[Sectioned Advanced Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/SectionedAdvancedPipeline.piper)  

> $\textcolor{gray}{\textsf{// Pipeline with section, paragraph and list detection, degree-of and location-of relations ... }}$<br>
> $\textcolor{gray}{\textsf{// events, times, temporal relations, document creation time relations and coreference resolution. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Sectioned Relation and Temporal pipeline }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [SectionedRelationTemporalPipeline](ctakes-temporal#Sectioned-Relation-Temporal-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [CorefSubPipe](ctakes-coreference#Coref-Sub-Pipe)<br>
</details>


### Sectioned Coref Pipeline
<details>
<summary> Pipeline with section, paragraph and list detection and coreference resolution.</summary>

[Sectioned Coref Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/SectionedCorefPipeline.piper)  

> $\textcolor{gray}{\textsf{// Pipeline with section, paragraph and list detection and coreference resolution. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Pipeline with section, paragraph and list detection }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [SectionedFastPipeline](ctakes-clinical-pipeline#Sectioned-Fast-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [CorefSubPipe](ctakes-coreference#Coref-Sub-Pipe)<br>
</details>


### Sectioned Relation Coref Pipeline
<details>
<summary> Pipeline with section, paragraph and list detection, degree-of and location-of relations and coreferences.</summary>

[Sectioned Relation Coref Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/SectionedRelationCorefPipeline.piper)  

> $\textcolor{gray}{\textsf{// Pipeline with section, paragraph and list detection, degree-of and location-of relations and coreferences. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Pipeline with section, paragraph and list detection with degree-of and location-of relations }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [SectionedRelationPipeline](ctakes-relation-extractor#Sectioned-Relation-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [CorefSubPipe](ctakes-coreference#Coref-Sub-Pipe)<br>
</details>


### Sectioned Temporal Coref Pipeline
<details>
<summary> Pipeline with section, paragraph and list detection, events, times, temporal relations and document creation time relations.</summary>

[Sectioned Temporal Coref Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/SectionedTemporalCorefPipeline.piper)  

> $\textcolor{gray}{\textsf{// Pipeline with section, paragraph and list detection, events, times, temporal relations and document creation time relations. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Pipeline with section, paragraph and list detection and temporal }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [SectionedTemporalPipeline](ctakes-temporal#Sectioned-Temporal-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [CorefSubPipe](ctakes-coreference#Coref-Sub-Pipe)<br>
</details>


### Ts Coref Sub Pipe
<details>
<summary> Commands and parameters to create a thread-safe default coreference processing sub-pipeline.</summary>

[Ts Coref Sub Pipe](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsCorefSubPipe.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a thread-safe default coreference processing sub-pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// This is not a full pipeline. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// A Dependency Parser is necessary, but is usually added for assertion so don't add one here }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Constituency Parser adds Terminal Treebank Nodes, needed to create Markables }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeConstituencyParser}}$<br>
> <br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{DeterministicMarkableAnnotator}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeMarkableSalienceAnnotator}}$ /org/apache/ctakes/temporal/models/salience/model.jar<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeMentionClusterCoreferencer}}$ /org/apache/ctakes/coreference/models/mention-cluster/model.jar<br>
</details>


### Ts Default Advanced Pipeline
<details>
<summary> Thread-safe Pipeline with degree-of and location-of relations, events, times, temporal relations, document creation time relations and coreferences.</summary>

[Ts Default Advanced Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsDefaultAdvancedPipeline.piper)  

> $\textcolor{gray}{\textsf{// Thread-safe Pipeline with degree-of and location-of relations, events, times, temporal relations, document creation time relations and coreferences. }}$<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// Default Relation and Temporal pipeline }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsDefaultRelationTemporalPipeline](ctakes-temporal#Ts-Default-Relation-Temporal-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsCorefSubPipe](ctakes-coreference#Ts-Coref-Sub-Pipe)<br>
</details>


### Ts Default Coref Pipeline
<details>
<summary> Thread-safe Pipeline with  coreference resolution.</summary>

[Ts Default Coref Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsDefaultCorefPipeline.piper)  

> $\textcolor{gray}{\textsf{// Thread-safe Pipeline with  coreference resolution. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Pipeline }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsDefaultFastPipeline](ctakes-clinical-pipeline#Ts-Default-Fast-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsCorefSubPipe](ctakes-coreference#Ts-Coref-Sub-Pipe)<br>
</details>


### Ts Default Relation Coref Pipeline
<details>
<summary> Thread-safe Pipeline with degree-of and location-of relations and coreference resolution.</summary>

[Ts Default Relation Coref Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsDefaultRelationCorefPipeline.piper)  

> $\textcolor{gray}{\textsf{// Thread-safe Pipeline with degree-of and location-of relations and coreference resolution. }}$<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// Pipeline with degree-of and location-of relations }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsDefaultRelationPipeline](ctakes-relation-extractor#Ts-Default-Relation-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsCorefSubPipe](ctakes-coreference#Ts-Coref-Sub-Pipe)<br>
</details>


### Ts Default Temporal Coref Pipeline
<details>
<summary> Thread-safe Pipeline with events, times, temporal relations, document creation time relations and coreferences.</summary>

[Ts Default Temporal Coref Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsDefaultTemporalCorefPipeline.piper)  

> $\textcolor{gray}{\textsf{// Thread-safe Pipeline with events, times, temporal relations, document creation time relations and coreferences. }}$<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// Default Temporal pipeline }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsDefaultTemporalPipeline](ctakes-temporal#Ts-Default-Temporal-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsCorefSubPipe](ctakes-coreference#Ts-Coref-Sub-Pipe)<br>
</details>


### Ts Sectioned Advanced Pipeline
<details>
<summary> Thread-safe Pipeline with section, paragraph and list detection, degree-of and location-of relations ...</summary>

[Ts Sectioned Advanced Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsSectionedAdvancedPipeline.piper)  

> $\textcolor{gray}{\textsf{// Thread-safe Pipeline with section, paragraph and list detection, degree-of and location-of relations ... }}$<br>
> $\textcolor{gray}{\textsf{// events, times, temporal relations, document creation time relations and coreference resolution. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Sectioned Relation and Temporal pipeline }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsSectionedRelationTemporalPipeline](ctakes-temporal#Ts-Sectioned-Relation-Temporal-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsCorefSubPipe](ctakes-coreference#Ts-Coref-Sub-Pipe)<br>
</details>


### Ts Sectioned Coref Pipeline
<details>
<summary> Thread-safe Pipeline with section, paragraph and list detection and coreference resolution.</summary>

[Ts Sectioned Coref Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsSectionedCorefPipeline.piper)  

> $\textcolor{gray}{\textsf{// Thread-safe Pipeline with section, paragraph and list detection and coreference resolution. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Pipeline with section, paragraph and list detection }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsSectionedFastPipeline](ctakes-clinical-pipeline#Ts-Sectioned-Fast-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsCorefSubPipe](ctakes-coreference#Ts-Coref-Sub-Pipe)<br>
</details>


### Ts Sectioned Relation Coref Pipeline
<details>
<summary> Thread-safe Pipeline with section, paragraph and list detection, degree-of and location-of relations and coreferences.</summary>

[Ts Sectioned Relation Coref Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsSectionedRelationCorefPipeline.piper)  

> $\textcolor{gray}{\textsf{// Thread-safe Pipeline with section, paragraph and list detection, degree-of and location-of relations and coreferences. }}$<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// Pipeline with section, paragraph and list detection with degree-of and location-of relations }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsSectionedRelationPipeline](ctakes-relation-extractor#Ts-Sectioned-Relation-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsCorefSubPipe](ctakes-coreference#Ts-Coref-Sub-Pipe)<br>
</details>


### Ts Sectioned Temporal Coref Pipeline
<details>
<summary> Thread-safe Pipeline with section, paragraph and list detection, events, times, temporal relations and document creation time relations.</summary>

[Ts Sectioned Temporal Coref Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsSectionedTemporalCorefPipeline.piper)  

> $\textcolor{gray}{\textsf{// Thread-safe Pipeline with section, paragraph and list detection, events, times, temporal relations and document creation time relations. }}$<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// Pipeline with section, paragraph and list detection and temporal }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsSectionedTemporalPipeline](ctakes-temporal#Ts-Sectioned-Temporal-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsCorefSubPipe](ctakes-coreference#Ts-Coref-Sub-Pipe)<br>
</details>


