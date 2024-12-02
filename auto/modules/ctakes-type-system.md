

### Word Annotator
<details>
<summary>Differentiates a token as being a word rather than a punctuation, symbol, newline, contraction, or number.
Equivalent to cTAKES: edu.mayo.bmi.uima.core.type.WordToken</summary>

**Parent Name:** `BaseToken`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| capitalization |  | uima.cas.Integer |  |
| numPosition |  | uima.cas.Integer |  |
| suggestion |  | uima.cas.String |  |
| canonicalForm |  | uima.cas.String |  |
</details>

### Base Annotator
<details>
<summary>A supertype for tokens subsuming word, punctuation, symbol, newline, contraction, or number.  Includes parts of speech, which are grammatical categories, e.g., noun (NN) or preposition (IN) that use Penn Treebank tags with a few additions.
Equivalent to cTAKES: edu.mayo.bmi.uima.core.type.BaseToken</summary>

**Parent Name:** `Annotation`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| tokenNumber |  | uima.cas.Integer |  |
| normalizedForm |  | uima.cas.String |  |
| partOfSpeech |  | uima.cas.String |  |
| lemmaEntries |  | uima.cas.FSList | Lemma |
</details>

### Contraction Annotator

No <features> section found.


### DocumentID
<details>
<summary>Equivalent to cTAKES: org.apache.ctakes.typesystem.type.DocumentID, but its supertype changed to uima.cas.TOP</summary>

**Parent Name:** `TOP`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| documentID |  | uima.cas.String |  |
</details>

### DocumentIdPrefix
<details>
<summary>Can specify a prefix to a document ID. Useful for directory tree retention.</summary>

**Parent Name:** `TOP`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| documentIdPrefix |  | uima.cas.String |  |
</details>

### DocumentPath
<details>
<summary>Can specify the full path to a document source. Useful for directory retention.</summary>

**Parent Name:** `TOP`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| documentPath |  | uima.cas.String |  |
</details>

### Lemma
<details>
<summary>Stores a lemma (canonical form of a token).  Inherits from uima.cas.TOP, allowing for reuse of standardized forms across the CAS. 
Equivalent to cTAKES: edu.mayo.bmi.uima.core.type.Lemma</summary>

**Parent Name:** `TOP`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| key |  | uima.cas.String |  |
| posTag |  | uima.cas.String |  |
</details>

### Newline Annotator

No <features> section found.


### Num Annotator
<details>
<summary>Differentiates a token as being a number rather than a punctuation, symbol, newline, word, or contraction. 
Equivalent to cTAKES: edu.mayo.bmi.uima.core.type.NumToken</summary>

**Parent Name:** `BaseToken`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| numType |  | uima.cas.Integer |  |
</details>

### OntologyConcept
<details>
<summary>Ontologies (e.g., SNOMED-CT) provide an expert semantic representation for concepts. They typically assign a code to a concept and normalize across various textual representations of that concept.  
IdentifiedAnnotation and Elements may point to these normalized concept representations to indicate clinical concepts.
Equivalent to cTAKES: edu.mayo.bmi.uima.core.type.OntologyConcept</summary>

**Parent Name:** `TOP`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| codingScheme |  | uima.cas.String |  |
| code |  | uima.cas.String |  |
| oid |  | uima.cas.String |  |
| oui | holds the rxnorm unique identifier for a given drug mention.
							TODO: change this attribute because of name clash (UMLS/SNOMED) | uima.cas.String |  |
| score | Word Sense disambiguation: if this named entity is assigned multiple ontologyConcepts, the score represents how similar this sense is to surrounding senses (higher scores = more likely to be the correct sense) | uima.cas.Double |  |
| disambiguated | Word Sense disambiguation: if this named entity is assigned multiple ontologyConcepts, then the OntologyConcept with disambiguated=true is the most likely sense | uima.cas.Boolean |  |
</details>

### Punctuation Annotator

No <features> section found.


### Segment
<details>
<summary>A section of a clinical text, e.g., Diagnosis, Current Medications, Problem List.  Different segments often have differing sublanguages and clinical relevance.     
Equivalent to cTAKES: edu.mayo.bmi.uima.core.type.Segment</summary>

**Parent Name:** `Annotation`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| id |  | uima.cas.String |  |
| preferredText | preferredText is the normalized/resolved section name.  Normally, this is populated by the Sectionizer and would contain the HL7/CCDA section name. | uima.cas.String |  |
| tagText | tagText is the unresolved section name; the raw text in the document indicating (tagging) the
                  section. Basically covered text of the section's tag. | uima.cas.String |  |
</details>

### Sentence
<details>
<summary>Sentences may or may not be fully-formed and grammatical.  They form the unit of analysis for some downstream components (e.g., constituency parsers).
Equivalent to cTAKES: edu.mayo.bmi.uima.core.type.Sentence</summary>

**Parent Name:** `Annotation`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| sentenceNumber |  | uima.cas.Integer |  |
| segmentId |  | uima.cas.String |  |
</details>

### Symbol Annotator

No <features> section found.


### UmlsConcept
<details>
<summary>Concepts in the Unified Medical Language System (UMLS) Metathesaurus have a concept unique identifier (CUI) and a type unique identifier (TUI, i.e., semantic type) which are curated, normalized codes. For example, "pain" would have a cui=C0030193 and tui=T184.
Equivalent to cTAKES: edu.mayo.bmi.uima.core.type.UmlsConcept</summary>

**Parent Name:** `OntologyConcept`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| cui |  | uima.cas.String |  |
| tui |  | uima.cas.String |  |
| preferredText | preferredText is the preferred term. normally his is	 
           	the UMLS preferred name. | uima.cas.String |  |
</details>

### Chunk
<details>
<summary>Chunks are syntactic groupings of tokens, and are the results of a shallow parser (chunker).  Possible chunkTypes follow Penn Treebank guidelines, e.g., noun phrase (NP) or prepositional phrase (PP) 
Equivalent to cTAKES: edu.mayo.bmi.uima.chunker.type.Chunk</summary>

**Parent Name:** `Annotation`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| chunkType |  | uima.cas.String |  |
</details>

### NP

No <features> section found.


### ADJP

No <features> section found.


### ADVP

No <features> section found.


### CONJP

No <features> section found.


### INTJ

No <features> section found.


### LST

No <features> section found.


### PP

No <features> section found.


### PRT

No <features> section found.


### SBAR

No <features> section found.


### UCP

No <features> section found.


### VP

No <features> section found.


### O

No <features> section found.


### RomanNumeralAnnotation

No <features> section found.


### FractionAnnotation

No <features> section found.


### DateAnnotation

No <features> section found.


### TimeAnnotation

No <features> section found.


### RangeAnnotation

No <features> section found.


### MeasurementAnnotation

No <features> section found.


### PersonTitleAnnotation

No <features> section found.


### ContextAnnotation
<details>
<summary>Contextual information of an entity. Equivalent to cTAKES: edu.mayo.bmi.uima.context.type.ContextAnnotation</summary>

**Parent Name:** `IdentifiedAnnotation`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| FocusText |  | uima.cas.String |  |
| Scope |  | uima.cas.String |  |
</details>

### LookupWindowAnnotation

No <features> section found.


### MedicationRoute
<details>
<summary>Means by which the medication was taken or administered.  Value set includes Topical, Enteral_Oral, Parenteral_Intravenous, Other, undetermined, etc.</summary>

**Parent Name:** `Attribute`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| value |  | uima.cas.String |  |
</details>

### MedicationForm
<details>
<summary>Form of this medication.  Value set includes tablet, capsule, liquid, inhalant, gel, other, etc.</summary>

**Parent Name:** `Attribute`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| value |  | uima.cas.String |  |
</details>

### MedicationStrength
<details>
<summary>Strength indicates the strength number and unit of the prescribed drug.  E.g. "5 mg" in "one 5 mg tablet twice-a-day for 2 weeks"</summary>

**Parent Name:** `Attribute`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| number |  | uima.cas.String |  |
| unit | the unit of measurement | uima.cas.String |  |
</details>

### MedicationDuration
<details>
<summary>The amount of time after which a medication should stop being used, e.g., "2 weeks" in "one 5 mg tablet twice-a-day for 2 weeks"</summary>

**Parent Name:** `Attribute`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| value |  | uima.cas.String |  |
</details>

### MedicationDosage
<details>
<summary>Dosage indicates how much of a prescribed drug should be taken.  E.g. "one" in "one 5 mg tablet twice-a-day for 2 weeks"</summary>

**Parent Name:** `Attribute`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| value |  | uima.cas.String |  |
</details>

### MedicationFrequency
<details>
<summary>How often a medication should be used. e.g., BID or b.i.d. or "twice-a-day" would have a number=2 and unit=day.</summary>

**Parent Name:** `Attribute`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| number |  | uima.cas.String |  |
| unit | The periodic unit used, e.g day, month, hour, etc. | uima.cas.String |  |
</details>

### MedicationStatusChange
<details>
<summary>Status refers to the whether the medication is currently being taken or not.  Value set: start, stop, increase, decrease, no change.</summary>

**Parent Name:** `Attribute`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| value | Indicates the change status of 'stop', 'start', 'increase', 'decrease', or 'noChange'. | uima.cas.String |  |
</details>

### ProcedureDevice
<details>
<summary>Corresponds to the UMLS Devices semantic group: medical device and research device. 
Example: arterial line has a Medical Device semantic type. This is qualifying information on how a procedure was done.</summary>

**Parent Name:** `Attribute`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| value |  | uima.cas.String |  |
</details>

### ProcedureMethod
<details>
<summary>The way or the equipment used to give or administration something (medication, test). This corresponds to the Procedures UMLS semantic group.
More qualifying information on how the procedure was done.</summary>

**Parent Name:** `Attribute`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| value |  | uima.cas.String |  |
</details>

### LabDeltaFlag
<details>
<summary>An indicator to warn that the laboratory test result has changed significantly from the previous identical laboratory test result.</summary>

**Parent Name:** `Attribute`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| value |  | uima.cas.String |  |
</details>

### LabValue
<details>
<summary>Quantitative results of a laboratory, with number and unit.</summary>

**Parent Name:** `Attribute`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| number |  | uima.cas.String |  |
| unit |  | uima.cas.String |  |
</details>

### LabReferenceRange
<details>
<summary>Holds a narrative (i.e. string) reference range</summary>

**Parent Name:** `Attribute`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| value |  | uima.cas.String |  |
</details>

### BodyLaterality
<details>
<summary>The proximity of the location in anatomical terms (distal, proximal, superior, anterior and etc.). This is finer-grained to allow combinations of values.</summary>

**Parent Name:** `Attribute`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| value |  | uima.cas.String |  |
</details>

### BodySide
<details>
<summary>Value set: unmarked (default), left, right, bilateral</summary>

**Parent Name:** `Attribute`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| value |  | uima.cas.String |  |
</details>

### Course
<details>
<summary>An indication of progress or decline of a condition.  Value set: unmarked (default), changed, increased, decreased, improved, worsened, resolved</summary>

**Parent Name:** `Attribute`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| value |  | uima.cas.String |  |
</details>

### Severity
<details>
<summary>An explicitly-mentioned indication of the seriousness of a condition.  Value Set: unmarked (default), severe, moderate, slight</summary>

**Parent Name:** `Attribute`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| value |  | uima.cas.String |  |
</details>

### AnatomicalSite
<details>
<summary>A body part or area, corresponding to the UMLS semantic group of Anatomy.  An Entity based on generic Clinical Element Models (CEMs)</summary>

**Parent Name:** `Entity`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| bodyLaterality |  | org.apache.ctakes.typesystem.type.refsem.BodyLaterality |  |
| bodySide |  | org.apache.ctakes.typesystem.type.refsem.BodySide |  |
</details>

### Medication
<details>
<summary>This is an Event from the UMLS semantic group of Chemicals and Drugs, pruned by RxNORM source.  Based on generic Clinical Element Models (CEMs)</summary>

**Parent Name:** `Event`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| medicationFrequency |  | org.apache.ctakes.typesystem.type.refsem.MedicationFrequency |  |
| medicationDuration |  | org.apache.ctakes.typesystem.type.refsem.MedicationDuration |  |
| medicationRoute |  | org.apache.ctakes.typesystem.type.refsem.MedicationRoute |  |
| medicationStatusChange |  | org.apache.ctakes.typesystem.type.refsem.MedicationStatusChange |  |
| medicationDosage |  | org.apache.ctakes.typesystem.type.refsem.MedicationDosage |  |
| medicationStrength |  | org.apache.ctakes.typesystem.type.refsem.MedicationStrength |  |
| medicationForm |  | org.apache.ctakes.typesystem.type.refsem.MedicationForm |  |
| startDate |  | org.apache.ctakes.typesystem.type.refsem.Date |  |
| endDate |  | org.apache.ctakes.typesystem.type.refsem.Date |  |
| relativeTemporalContext |  | org.apache.ctakes.typesystem.type.relation.TemporalRelation |  |
| dosageCount |  | org.apache.ctakes.typesystem.type.refsem.DosageCount |  |
| dose |  | org.apache.ctakes.typesystem.type.refsem.Dose |  |
| totalDose |  | org.apache.ctakes.typesystem.type.refsem.TotalDose |  |
| form |  | org.apache.ctakes.typesystem.type.refsem.Form |  |
| route |  | org.apache.ctakes.typesystem.type.refsem.Route |  |
| frequency |  | org.apache.ctakes.typesystem.type.refsem.Frequency |  |
| duration |  | org.apache.ctakes.typesystem.type.refsem.Duration |  |
| statusChange |  | org.apache.ctakes.typesystem.type.refsem.StatusChange |  |
</details>

### Procedure
<details>
<summary>This is an Event from the UMLS semantic group of Procedures (except that Laboratory procedures are separate).  Based on generic Clinical Element Models (CEMs)</summary>

**Parent Name:** `Event`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| bodyLaterality |  | org.apache.ctakes.typesystem.type.refsem.BodyLaterality |  |
| bodySide |  | org.apache.ctakes.typesystem.type.refsem.BodySide |  |
| bodyLocation |  | org.apache.ctakes.typesystem.type.relation.LocationOf |  |
| procedureDevice |  | org.apache.ctakes.typesystem.type.refsem.ProcedureDevice |  |
| endTime |  | org.apache.ctakes.typesystem.type.refsem.Time |  |
| method |  | org.apache.ctakes.typesystem.type.refsem.ProcedureMethod |  |
| startTime |  | org.apache.ctakes.typesystem.type.refsem.Time |  |
| relativeTemporalContext |  | org.apache.ctakes.typesystem.type.relation.TemporalRelation |  |
| anatomicalSite | Anatomical site replaces the circular bodyLocation relation plus bodyLaterality and bodySide. | org.apache.ctakes.typesystem.type.refsem.AnatomicalSite |  |
| dosageCount |  | org.apache.ctakes.typesystem.type.refsem.DosageCount |  |
| dose |  | org.apache.ctakes.typesystem.type.refsem.Dose |  |
| totalDose |  | org.apache.ctakes.typesystem.type.refsem.TotalDose |  |
| form |  | org.apache.ctakes.typesystem.type.refsem.Form |  |
| route |  | org.apache.ctakes.typesystem.type.refsem.Route |  |
| frequency |  | org.apache.ctakes.typesystem.type.refsem.Frequency |  |
| duration |  | org.apache.ctakes.typesystem.type.refsem.Duration |  |
| statusChange |  | org.apache.ctakes.typesystem.type.refsem.StatusChange |  |
</details>

### SignSymptom
<details>
<summary>This is an Event from the UMLS semantic group of Sign or Symptom.  Based on generic Clinical Element Models (CEMs)</summary>

**Parent Name:** `Event`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| alleviatingFactor |  | org.apache.ctakes.typesystem.type.relation.ElementRelation |  |
| bodyLaterality |  | org.apache.ctakes.typesystem.type.refsem.BodyLaterality |  |
| bodySide |  | org.apache.ctakes.typesystem.type.refsem.BodySide |  |
| bodyLocation |  | org.apache.ctakes.typesystem.type.relation.LocationOf |  |
| course |  | org.apache.ctakes.typesystem.type.refsem.Course |  |
| duration |  | org.apache.ctakes.typesystem.type.relation.TemporalRelation |  |
| endTime |  | org.apache.ctakes.typesystem.type.refsem.Time |  |
| exacerbatingFactor |  | org.apache.ctakes.typesystem.type.relation.ElementRelation |  |
| severity |  | uima.cas.String |  |
| startTime |  | org.apache.ctakes.typesystem.type.refsem.Time |  |
| relativeTemporalContext |  | org.apache.ctakes.typesystem.type.relation.TemporalRelation |  |
</details>

### DiseaseDisorder
<details>
<summary>This is an Event from the UMLS semantic group of Disorders (except that Sign and Symptom types are separate).  Based on generic Clinical Element Models (CEMs)</summary>

**Parent Name:** `Event`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| alleviatingFactor |  | org.apache.ctakes.typesystem.type.relation.ElementRelation |  |
| associatedSignSymptom |  | org.apache.ctakes.typesystem.type.relation.ManifestationOf |  |
| bodyLaterality |  | org.apache.ctakes.typesystem.type.refsem.BodyLaterality |  |
| bodySide |  | org.apache.ctakes.typesystem.type.refsem.BodySide |  |
| bodyLocation |  | org.apache.ctakes.typesystem.type.relation.LocationOf |  |
| course |  | org.apache.ctakes.typesystem.type.refsem.Course |  |
| duration |  | org.apache.ctakes.typesystem.type.relation.TemporalRelation |  |
| endTime |  | org.apache.ctakes.typesystem.type.refsem.Time |  |
| exacerbatingFactor |  | org.apache.ctakes.typesystem.type.relation.ElementRelation |  |
| startTime |  | org.apache.ctakes.typesystem.type.refsem.Time |  |
| relativeTemporalContext |  | org.apache.ctakes.typesystem.type.relation.TemporalRelation |  |
</details>

### Lab
<details>
<summary>This is an Event from the UMLS semantic group of Laboratory Procedures.  Based on generic Clinical Element Models (CEMs)</summary>

**Parent Name:** `Event`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| abnormalInterpretation |  | org.apache.ctakes.typesystem.type.relation.DegreeOf |  |
| deltaFlag |  | org.apache.ctakes.typesystem.type.refsem.LabDeltaFlag |  |
| labValue |  | org.apache.ctakes.typesystem.type.refsem.LabValue |  |
| ordinalInterpretation |  | org.apache.ctakes.typesystem.type.relation.DegreeOf |  |
| referenceRangeNarrative |  | org.apache.ctakes.typesystem.type.refsem.LabReferenceRange |  |
</details>

### Element
<details>
<summary>A basic semantic unit that refers to something in the real world, including Entities, Events, Attributes, Dates.  Element inherits from uima.cas.TOP to combine textual mentions of these real-world objects.</summary>

**Parent Name:** `TOP`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| id |  | uima.cas.Integer |  |
| ontologyConcept |  | org.apache.ctakes.typesystem.type.refsem.OntologyConcept |  |
| mentions |  | uima.cas.FSArray | IdentifiedAnnotation |
| discoveryTechnique |  | uima.cas.Integer |  |
| confidence |  | uima.cas.Double |  |
| conditional |  | uima.cas.Boolean |  |
| generic |  | uima.cas.Boolean |  |
| subject |  | uima.cas.String |  |
| polarity |  | uima.cas.Integer |  |
| uncertainty |  | uima.cas.Integer |  |
| historyOf |  | uima.cas.Integer |  |
</details>

### Time
<details>
<summary>A normalized form for Time annotations.  Inherits from Element, but some fields may be unused.</summary>

**Parent Name:** `Element`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| normalizedForm |  | uima.cas.String |  |
</details>

### Date
<details>
<summary>A normalized form for dates, namely with day, month, and year.  A subtype of Element but may not use all inherited attributes.</summary>

**Parent Name:** `Element`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| day |  | uima.cas.String |  |
| month |  | uima.cas.String |  |
| year |  | uima.cas.String |  |
</details>

### Event
<details>
<summary>A real-world event; similar to Entity, but may bear some temporal properties and relationships.  In the constrained clinical context, many concepts are discussed as instances with some temporal component, e.g., Medications, Labs.</summary>

**Parent Name:** `Element`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| properties |  | org.apache.ctakes.typesystem.type.refsem.EventProperties |  |
</details>

### Entity

No <features> section found.


### Attribute

No <features> section found.


### EventProperties
<details>
<summary>A set of mostly temporal properties that are unique to Events.</summary>

**Parent Name:** `TOP`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| contextualModality |  | uima.cas.String |  |
| contextualAspect |  | uima.cas.String |  |
| permanence |  | uima.cas.String |  |
| category | Type of Event. | uima.cas.String |  |
| aspect |  | uima.cas.String |  |
| docTimeRel |  | uima.cas.String |  |
| degree |  | uima.cas.String |  |
| polarity |  | uima.cas.Integer |  |
</details>

### Relation
<details>
<summary>A superclass for semantic relationships between Elements.  For example, one might consider TemporalRelations or UMLSRelations between a Medication and a Disorder.  The "category" feature indicates what kind of relation it is.</summary>

**Parent Name:** `TOP`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| id |  | uima.cas.Integer |  |
| category |  | uima.cas.String |  |
| discoveryTechnique |  | uima.cas.Integer |  |
| confidence |  | uima.cas.Double |  |
| polarity |  | uima.cas.Integer |  |
| uncertainty |  | uima.cas.Integer |  |
| conditional | Whether the relation is conditional/hypothetical. Example: "If the patient's tumor returns, we can treat it with Oxaliplatin."
This instantiates a manages/treats relation which should be marked as conditional=true, with the "if" marked as the cue. | uima.cas.Boolean |  |
</details>

### RelationArgument
<details>
<summary>Relations are like lines connecting two or more endpoints.  RelationArguments are used as endpoints that are text spans via the "argument" feature. The directed relations should specify a "role" feature.</summary>

**Parent Name:** `TOP`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| id |  | uima.cas.Integer |  |
| argument |  | uima.tcas.Annotation |  |
| role |  | uima.cas.String |  |
| participatesIn |  | uima.cas.FSList | Relation |
</details>

### BinaryTextRelation
<details>
<summary>A super-type for relationships between two spans of text.</summary>

**Parent Name:** `Relation`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| arg1 |  | org.apache.ctakes.typesystem.type.relation.RelationArgument |  |
| arg2 |  | org.apache.ctakes.typesystem.type.relation.RelationArgument |  |
</details>

### CollectionTextRelation
<details>
<summary></summary>

**Parent Name:** `Relation`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| members | A super-type for relationships between multiple spans of text. | uima.cas.FSList | RelationArgument |
</details>

### UMLSRelation

No <features> section found.


### CoreferenceRelation

No <features> section found.


### ElementRelation
<details>
<summary>A super-type referring to real-world semantic relationships, e.g., TemporalRelations between two Events.</summary>

**Parent Name:** `Relation`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| arg1 |  | org.apache.ctakes.typesystem.type.refsem.Element |  |
| arg2 |  | org.apache.ctakes.typesystem.type.refsem.Element |  |
</details>

### AttributeRelation
<details>
<summary>A real-world relationship between an Element and an Attribute.</summary>

**Parent Name:** `Relation`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| arg1 |  | org.apache.ctakes.typesystem.type.refsem.Element |  |
| arg2 |  | org.apache.ctakes.typesystem.type.refsem.Attribute |  |
</details>

### TemporalRelation

No <features> section found.


### Affects

No <features> section found.


### ResultOf

No <features> section found.


### ManifestationOf

No <features> section found.


### LocationOf

No <features> section found.


### DegreeOf

No <features> section found.


### AffectsTextRelation

No <features> section found.


### CausesBringsAbout

No <features> section found.


### CausesBringsAboutTextRelation

No <features> section found.


### ComplicatesDisrupts

No <features> section found.


### ComplicatesDisruptsTextRelation

No <features> section found.


### Contraindicates

No <features> section found.


### ContraindicatesTextRelation

No <features> section found.


### Diagnoses

No <features> section found.


### DiagnosesTextRelation

No <features> section found.


### Indicates

No <features> section found.


### IndicatesTextRelation

No <features> section found.


### IsIndicatedFor

No <features> section found.


### IsIndicatedForTextRelation

No <features> section found.


### ManagesTreats

No <features> section found.


### Prevents

No <features> section found.


### PreventsTextRelation

No <features> section found.


### DegreeOfTextRelation

No <features> section found.


### LocationOfTextRelation

No <features> section found.


### ManagesTreatsTextRelation

No <features> section found.


### ManifestationOfTextRelation

No <features> section found.


### ResultOfTextRelation

No <features> section found.


### AspectualTextRelation

No <features> section found.


### TemporalTextRelation

No <features> section found.


### Demographics
<details>
<summary>Demographic information about the patient in a clinical document.  Typically comes from structured metadata.</summary>

**Parent Name:** `TOP`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| birthDate |  | uima.cas.String |  |
| deathDate |  | uima.cas.String |  |
| gender |  | uima.cas.String |  |
| firstName |  | uima.cas.String |  |
| middleName |  | uima.cas.String |  |
| lastName |  | uima.cas.String |  |
| firstNameSoundex |  | uima.cas.String |  |
| lastNameSoundex |  | uima.cas.String |  |
</details>

### SourceData
<details>
<summary>Information about the caregiving setting for the clinical document.  Typically comes from structured metadata.</summary>

**Parent Name:** `TOP`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| noteTypeCode |  | uima.cas.String |  |
| noteSubTypeCode |  | uima.cas.String |  |
| authorSpecialty |  | uima.cas.String |  |
| documentStandard |  | uima.cas.String |  |
| sourceInstanceId |  | uima.cas.String |  |
| sourceRevisionNbr |  | uima.cas.Integer |  |
| sourceRevisionDate |  | uima.cas.String |  |
| sourceOriginalDate |  | uima.cas.String |  |
| sourceInstitution |  | uima.cas.String |  |
| sourceEncounterId |  | uima.cas.String |  |
| sourceApplication |  | uima.cas.String |  |
</details>

### Metadata
<details>
<summary>Structured data that captures information about the document, patient, or context of the clinical text.</summary>

**Parent Name:** `TOP`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| patientIdentifier | Represents a text identifier for the patient. | uima.cas.String |  |
| patientID | patientID is a simple long. Could be renamed to patientNum. | uima.cas.Long |  |
| providerID |  | uima.cas.LongArray |  |
| sourceData |  | org.apache.ctakes.typesystem.type.structured.SourceData |  |
| demographics |  | org.apache.ctakes.typesystem.type.structured.Demographics |  |
</details>

### TreebankNode
<details>
<summary>A Penn Treebank-style tree node.  Conforms to PTB 2.0 guidelines.</summary>

**Parent Name:** `Annotation`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| nodeType |  | uima.cas.String |  |
| nodeValue |  | uima.cas.String |  |
| leaf |  | uima.cas.Boolean |  |
| parent |  | org.apache.ctakes.typesystem.type.syntax.TreebankNode |  |
| children |  | uima.cas.FSArray | TreebankNode |
| nodeTags |  | uima.cas.StringArray |  |
| headIndex | The head index tracks the index into the word tokens which is the syntactic head of a phrase. | uima.cas.Integer |  |
</details>

### TerminalTreebankNode
<details>
<summary>A Penn Treebank Node; as a terminal, there is an associated word, and the index of the word is a feature.</summary>

**Parent Name:** `TreebankNode`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| index | The index of this node in the top node's list of terminals. | uima.cas.Integer |  |
| tokenIndex | The tokenIndex of a terminal is n, where the terminal is the nth token in a sentence.  The value -1 means that this terminal does not correspond to a token (because it is a trace.)  We assume that each token corresponds to a terminal. | uima.cas.Integer |  |
</details>

### TopTreebankNode
<details>
<summary>A Penn Treebank Node; as the top node, this stores the whole subsumed sentence's parse tree as a string.  It also stores all the terminals, allowing for traversal of the tree bottom-up (top-down is implied through the TreebankNode's 'children' attribute).</summary>

**Parent Name:** `TreebankNode`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| treebankParse | A bracketed sentence string representing the parse tree. | uima.cas.String |  |
| terminals | Stores the terminal nodes of the parse tree.  This allows for bottom-up traversal of a tree. | uima.cas.FSArray | TerminalTreebankNode |
</details>

### ConllDependencyNode
<details>
<summary>A dependency parser node in the CONLL-X format, namely, where each node is a token with 10 fields.</summary>

**Parent Name:** `Annotation`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| id | The token's position in the sentence.  The ROOT node, present in every dependency parse, has id=0. | uima.cas.Integer |  |
| form |  | uima.cas.String |  |
| lemma |  | uima.cas.String |  |
| cpostag |  | uima.cas.String |  |
| postag |  | uima.cas.String |  |
| feats |  | uima.cas.String |  |
| head |  | org.apache.ctakes.typesystem.type.syntax.ConllDependencyNode |  |
| deprel |  | uima.cas.String |  |
| phead |  | org.apache.ctakes.typesystem.type.syntax.ConllDependencyNode |  |
| pdeprel |  | uima.cas.String |  |
</details>

### StanfordDependency

No <features> section found.


### IdentifiedAnnotation
<details>
<summary>Any span of text that has been discovered or flagged for some reason, such as a Named Entity.  Allows for mapping to an ontology.  Generalized from cTAKES: org.apache.ctakes.typesystem.type.IdentifiedAnnotation.</summary>

**Parent Name:** `Annotation`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| id |  | uima.cas.Integer |  |
| ontologyConceptArr |  | uima.cas.FSArray | OntologyConcept |
| typeID | The type of named entity (e.g. drug, disorder, ...) | uima.cas.Integer |  |
| segmentID |  | uima.cas.String |  |
| sentenceID | contains the sentence id of the sentence that contains the NE's text span | uima.cas.String |  |
| discoveryTechnique |  | uima.cas.Integer |  |
| confidence | The confidence of the annotation. | uima.cas.Float |  |
| polarity |  | uima.cas.Integer |  |
| uncertainty |  | uima.cas.Integer |  |
| conditional |  | uima.cas.Boolean |  |
| generic |  | uima.cas.Boolean |  |
| subject |  | uima.cas.String |  |
| historyOf |  | uima.cas.Integer |  |
| originalText | The covered text of the span or the disjoint spans that resulted in the creation of this
              IdentifiedAnnotation. If the covered text is from disjoint spans, they are separated by a delimeter. | uima.cas.FSArray |  |
</details>

### AssertionCuePhraseAnnotation
<details>
<summary>A cue phrase indicating potential negation, uncertainty, or conditional</summary>

**Parent Name:** `Annotation`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| id |  | uima.cas.Integer |  |
| cuePhraseCategory |  | uima.cas.String |  |
| cuePhraseAssertionFamily | which assertion family this cue phrase belongs to (negation, uncertainty, or conditional) | uima.cas.String |  |
| cuePhraseFirstWord | first word of cue phrase | uima.cas.String |  |
| cuePhrase | cue phrase itself (from lookup list) | uima.cas.String |  |
</details>

### EntityMention
<details>
<summary>A text string (IdentifiedAnnotation) that refers to an Entity.</summary>

**Parent Name:** `IdentifiedAnnotation`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| entity |  | org.apache.ctakes.typesystem.type.refsem.Entity |  |
</details>

### EventMention
<details>
<summary>A text string (IdentifiedAnnotation) that refers to an Event.</summary>

**Parent Name:** `IdentifiedAnnotation`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| event |  | org.apache.ctakes.typesystem.type.refsem.Event |  |
</details>

### MedicationEventMention
<details>
<summary>Deprecated.  As of cTAKEs 3.1, see org.apache.ctakes.typesystem.type.textsem.MedicationMention.</summary>

**Parent Name:** `EventMention`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| medicationFrequency |  | org.apache.ctakes.typesystem.type.refsem.MedicationFrequency |  |
| medicationDuration |  | org.apache.ctakes.typesystem.type.refsem.MedicationDuration |  |
| medicationRoute |  | org.apache.ctakes.typesystem.type.refsem.MedicationRoute |  |
| medicationStatusChange |  | org.apache.ctakes.typesystem.type.refsem.MedicationStatusChange |  |
| medicationDosage |  | org.apache.ctakes.typesystem.type.refsem.MedicationDosage |  |
| medicationStrength |  | org.apache.ctakes.typesystem.type.refsem.MedicationStrength |  |
| medicationForm |  | org.apache.ctakes.typesystem.type.refsem.MedicationForm |  |
| startDate |  | org.apache.ctakes.typesystem.type.refsem.Date |  |
| endDate |  | org.apache.ctakes.typesystem.type.refsem.Date |  |
</details>

### TimeMention
<details>
<summary>A text string (IdentifiedAnnotation) that refers to a Time (i.e., TIMEX3).</summary>

**Parent Name:** `IdentifiedAnnotation`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| date |  | org.apache.ctakes.typesystem.type.refsem.Date |  |
| time |  | org.apache.ctakes.typesystem.type.refsem.Time |  |
| timeClass | DATE, DURATION, QUANTIFIER, PREPOSTEXP, etc. | uima.cas.String |  |
</details>

### Modifier
<details>
<summary>A text string (IdentifiedAnnotation) that refers to an Attribute.</summary>

**Parent Name:** `IdentifiedAnnotation`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| normalizedForm |  | org.apache.ctakes.typesystem.type.refsem.Attribute |  |
| category |  | uima.cas.String |  |
</details>

### Predicate
<details>
<summary>Predicates are typically verbs and may participate in SemanticRoleRelations.  Follows PropBank standards with a few clinical additions.</summary>

**Parent Name:** `Annotation`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| relations |  | uima.cas.FSList | SemanticRoleRelation |
| frameSet |  | uima.cas.String |  |
</details>

### SemanticArgument
<details>
<summary>SemanticArguments are used for predicate-argument structures (SemanticRoleRelations).  The "label" features should contain the type of semantic role (e.g., ARG0, ARGM) that this argument has w.r.t. the predicate.</summary>

**Parent Name:** `Annotation`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| relation |  | org.apache.ctakes.typesystem.type.textsem.SemanticRoleRelation |  |
| label |  | uima.cas.String |  |
</details>

### SemanticRoleRelation
<details>
<summary>Predicate-argument structure used for semantic role labeling output.</summary>

**Parent Name:** `Relation`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| predicate |  | org.apache.ctakes.typesystem.type.textsem.Predicate |  |
| argument |  | org.apache.ctakes.typesystem.type.textsem.SemanticArgument |  |
</details>

### Paragraph

No <features> section found.


### List
<details>
<summary>A semi-structured text span, containing other Annotations (typically Sentences, other Lists, etc).</summary>

**Parent Name:** `Annotation`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| id |  | uima.cas.String |  |
| items |  | uima.cas.FSList | Annotation |
</details>

### ListEntry

No <features> section found.


### Pair
<details>
<summary>An Attribute-Value tuple.
Equivalent to cTAKES: edu.mayo.bmi.uima.core.type.Property</summary>

**Parent Name:** `TOP`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| attribute |  | uima.cas.String |  |
| value |  | uima.cas.String |  |
</details>

### Pairs
<details>
<summary>A brute force "hash" that stores multiple Pairs in a list. 
Equivalent to cTAKES: edu.mayo.bmi.uima.core.type.Properties</summary>

**Parent Name:** `TOP`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| pairs |  | uima.cas.FSArray | Pair |
</details>

### ProbabilityDistribution

No <features> section found.


### DocumentClassification
<details>
<summary></summary>

**Parent Name:** `TOP`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| label |  | uima.cas.String |  |
</details>

### MedicationRouteModifier

No <features> section found.


### MedicationFormModifier

No <features> section found.


### MedicationStrengthModifier

No <features> section found.


### MedicationDurationModifier

No <features> section found.


### MedicationDosageModifier

No <features> section found.


### MedicationFrequencyModifier

No <features> section found.


### MedicationStatusChangeModifier

No <features> section found.


### ProcedureDeviceModifier

No <features> section found.


### ProcedureMethodModifier

No <features> section found.


### LabDeltaFlagModifier

No <features> section found.


### LabValueModifier

No <features> section found.


### LabReferenceRangeModifier

No <features> section found.


### BodyLateralityModifier

No <features> section found.


### BodySideModifier

No <features> section found.


### CourseModifier

No <features> section found.


### SeverityModifier

No <features> section found.


### PolarityModifier
<details>
<summary>Used to indicate that a procedure or assertion did not occur or does not exist. If indicated, negation is present and polarity should be -1.  If not indicated, negation is not present and polarity should be +1 by default.</summary>

**Parent Name:** `Modifier`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| indicated |  | uima.cas.Boolean |  |
</details>

### ConditionalModifier
<details>
<summary>The Conditional modifier refers to mentions which could exist under certain circumstances.  If indicated, there are conditions under which an associated Named Entity mention might not be truly asserted.</summary>

**Parent Name:** `Modifier`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| indicated |  | uima.cas.Boolean |  |
</details>

### UncertaintyModifier
<details>
<summary>An introduction of a measure of doubt into a statement.  If indicated, there is uncertainty.</summary>

**Parent Name:** `Modifier`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| indicated |  | uima.cas.Boolean |  |
</details>

### GenericModifier
<details>
<summary>The Generic modifier indicates that a named entity mention is generic, i.e., not related to the instance of a disorder, sign/symptom, etc.</summary>

**Parent Name:** `Modifier`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| indicated |  | uima.cas.Boolean |  |
</details>

### SubjectModifier
<details>
<summary>The person the observation is on, i.e., a Person mention. This modifier refers to the entity experiencing the disorder.</summary>

**Parent Name:** `Modifier`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| value |  | uima.cas.String |  |
</details>

### HistoryOfModifier
<details>
<summary>An indication of explicit mentioning of a past history. The indicator captures only very explicit mentions of historicity.</summary>

**Parent Name:** `Modifier`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| indicated |  | uima.cas.Boolean |  |
</details>

### LabInterpretationModifier
<details>
<summary>Test result interpretations organized in a valued list e.g., "rare cells seen" or "few cells seen" in urinalysis, now combined with very_abnormal and abnormal.</summary>

**Parent Name:** `Modifier`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| value |  | uima.cas.String |  |
</details>

### MedicationAllergyModifier
<details>
<summary>Indication of whether the medication is mentioned in the context of Allergies.</summary>

**Parent Name:** `Modifier`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| indicated |  | uima.cas.Boolean |  |
</details>

### LabEstimatedModifier
<details>
<summary>Signals that the lab value was estimated, e.g., "GFR (estimated): 81".  True means that there is an indicator signalling that there was an estimation of the value.</summary>

**Parent Name:** `Modifier`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| indicated |  | uima.cas.Boolean |  |
</details>

### AnatomicalSiteMention
<details>
<summary>A text string that refers to a (AnatomicalSite) Entity.  A body part or area, corresponding to the UMLS semantic group of Anatomy.  Based on generic Clinical Element Models (CEMs)</summary>

**Parent Name:** `EntityMention`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| bodyLaterality |  | org.apache.ctakes.typesystem.type.textsem.BodyLateralityModifier |  |
| bodySide |  | org.apache.ctakes.typesystem.type.textsem.BodySideModifier |  |
</details>

### MedicationMention
<details>
<summary>A text string that refers to a (Medication) Event.  This is an Event from the UMLS semantic group of Chemicals and Drugs, pruned by RxNORM source.  Based on generic Clinical Element Models (CEMs)</summary>

**Parent Name:** `EventMention`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| medicationAllergy |  | org.apache.ctakes.typesystem.type.textsem.MedicationAllergyModifier |  |
| medicationFrequency |  | org.apache.ctakes.typesystem.type.textsem.MedicationFrequencyModifier |  |
| medicationDuration |  | org.apache.ctakes.typesystem.type.textsem.MedicationDurationModifier |  |
| medicationRoute |  | org.apache.ctakes.typesystem.type.textsem.MedicationRouteModifier |  |
| medicationStatusChange |  | org.apache.ctakes.typesystem.type.textsem.MedicationStatusChangeModifier |  |
| medicationDosage |  | org.apache.ctakes.typesystem.type.textsem.MedicationDosageModifier |  |
| medicationStrength |  | org.apache.ctakes.typesystem.type.textsem.MedicationStrengthModifier |  |
| medicationForm |  | org.apache.ctakes.typesystem.type.textsem.MedicationFormModifier |  |
| startDate |  | org.apache.ctakes.typesystem.type.textsem.TimeMention |  |
| endDate |  | org.apache.ctakes.typesystem.type.textsem.TimeMention |  |
| relativeTemporalContext |  | org.apache.ctakes.typesystem.type.relation.TemporalTextRelation |  |
| dosageCount |  | org.apache.ctakes.typesystem.type.textsem.DosageCountModifier |  |
| dose |  | org.apache.ctakes.typesystem.type.textsem.DoseModifier |  |
| totalDose |  | org.apache.ctakes.typesystem.type.textsem.TotalDoseModifier |  |
| form |  | org.apache.ctakes.typesystem.type.textsem.FormModifier |  |
| route |  | org.apache.ctakes.typesystem.type.textsem.RouteModifier |  |
| frequency |  | org.apache.ctakes.typesystem.type.textsem.FrequencyModifier |  |
| duration |  | org.apache.ctakes.typesystem.type.textsem.DurationModifier |  |
| statusChange |  | org.apache.ctakes.typesystem.type.textsem.StatusChangeModifier |  |
</details>

### ProcedureMention
<details>
<summary>A text string that refers to a (Procedure) Event.  This is from the UMLS semantic group of Procedures (except that Laboratory procedures are separate).  Based on generic Clinical Element Models (CEMs)</summary>

**Parent Name:** `EventMention`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| bodyLaterality |  | org.apache.ctakes.typesystem.type.textsem.BodyLateralityModifier |  |
| bodySide |  | org.apache.ctakes.typesystem.type.textsem.BodySideModifier |  |
| bodyLocation |  | org.apache.ctakes.typesystem.type.relation.LocationOfTextRelation |  |
| procedureDevice |  | org.apache.ctakes.typesystem.type.textsem.ProcedureDeviceModifier |  |
| endTime |  | org.apache.ctakes.typesystem.type.textsem.TimeMention |  |
| method |  | org.apache.ctakes.typesystem.type.textsem.ProcedureMethodModifier |  |
| startTime |  | org.apache.ctakes.typesystem.type.textsem.TimeMention |  |
| relativeTemporalContext |  | org.apache.ctakes.typesystem.type.relation.TemporalTextRelation |  |
| anatomicalSite | Anatomical site mention replaces the circular bodyLocation relation plus bodyLaterality and bodySide. | org.apache.ctakes.typesystem.type.textsem.AnatomicalSiteMention |  |
| dosageCount |  | org.apache.ctakes.typesystem.type.textsem.DosageCountModifier |  |
| dose |  | org.apache.ctakes.typesystem.type.textsem.DoseModifier |  |
| totalDose |  | org.apache.ctakes.typesystem.type.textsem.TotalDoseModifier |  |
| form |  | org.apache.ctakes.typesystem.type.textsem.FormModifier |  |
| route |  | org.apache.ctakes.typesystem.type.textsem.RouteModifier |  |
| frequency |  | org.apache.ctakes.typesystem.type.textsem.FrequencyModifier |  |
| duration |  | org.apache.ctakes.typesystem.type.textsem.DurationModifier |  |
| statusChange |  | org.apache.ctakes.typesystem.type.textsem.StatusChangeModifier |  |
</details>

### SignSymptomMention
<details>
<summary>A text string that refers to a (SignSymptom) Event.  This is from the UMLS semantic group of Sign or Symptom.  Based on generic Clinical Element Models (CEMs)</summary>

**Parent Name:** `EventMention`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| alleviatingFactor |  | org.apache.ctakes.typesystem.type.relation.ManagesTreatsTextRelation |  |
| bodyLaterality |  | org.apache.ctakes.typesystem.type.textsem.BodyLateralityModifier |  |
| bodySide |  | org.apache.ctakes.typesystem.type.textsem.BodySideModifier |  |
| bodyLocation |  | org.apache.ctakes.typesystem.type.relation.LocationOfTextRelation |  |
| course |  | org.apache.ctakes.typesystem.type.relation.DegreeOfTextRelation |  |
| duration |  | org.apache.ctakes.typesystem.type.relation.TemporalTextRelation |  |
| endTime |  | org.apache.ctakes.typesystem.type.textsem.TimeMention |  |
| exacerbatingFactor |  | org.apache.ctakes.typesystem.type.relation.ComplicatesDisruptsTextRelation |  |
| severity |  | org.apache.ctakes.typesystem.type.relation.DegreeOfTextRelation |  |
| startTime |  | org.apache.ctakes.typesystem.type.textsem.TimeMention |  |
| relativeTemporalContext |  | org.apache.ctakes.typesystem.type.relation.TemporalTextRelation |  |
</details>

### DiseaseDisorderMention
<details>
<summary>A text string that refers to a (DiseaseDisorder) Event.  This is from the UMLS semantic group of Disorders (except that Sign and Symptom types are separate).  Based on generic Clinical Element Models (CEMs)</summary>

**Parent Name:** `EventMention`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| alleviatingFactor |  | org.apache.ctakes.typesystem.type.relation.ManagesTreatsTextRelation |  |
| associatedSignSymptom |  | org.apache.ctakes.typesystem.type.relation.ManifestationOfTextRelation |  |
| bodyLaterality |  | org.apache.ctakes.typesystem.type.textsem.BodyLateralityModifier |  |
| bodySide |  | org.apache.ctakes.typesystem.type.textsem.BodySideModifier |  |
| bodyLocation |  | org.apache.ctakes.typesystem.type.relation.LocationOfTextRelation |  |
| course |  | org.apache.ctakes.typesystem.type.relation.DegreeOfTextRelation |  |
| duration |  | org.apache.ctakes.typesystem.type.relation.TemporalTextRelation |  |
| endTime |  | org.apache.ctakes.typesystem.type.textsem.TimeMention |  |
| exacerbatingFactor |  | org.apache.ctakes.typesystem.type.relation.ComplicatesDisruptsTextRelation |  |
| startTime |  | org.apache.ctakes.typesystem.type.textsem.TimeMention |  |
| relativeTemporalContext |  | org.apache.ctakes.typesystem.type.relation.TemporalTextRelation |  |
| severity |  | org.apache.ctakes.typesystem.type.relation.DegreeOfTextRelation |  |
</details>

### LabMention
<details>
<summary>A text string that refers to a (Lab) Event.  This is from the UMLS semantic group of Laboratory Procedures.  Based on generic Clinical Element Models (CEMs)</summary>

**Parent Name:** `EventMention`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| abnormalInterpretation |  | org.apache.ctakes.typesystem.type.relation.DegreeOfTextRelation |  |
| deltaFlag |  | org.apache.ctakes.typesystem.type.textsem.LabDeltaFlagModifier |  |
| labValue |  | org.apache.ctakes.typesystem.type.relation.ResultOfTextRelation |  |
| ordinalInterpretation |  | org.apache.ctakes.typesystem.type.relation.DegreeOfTextRelation |  |
| referenceRangeNarrative |  | org.apache.ctakes.typesystem.type.textsem.LabReferenceRangeModifier |  |
</details>

### Markable

No <features> section found.


### CollectionTextRelationIdentifiedAnnotationRelation
<details>
<summary>A relation between a chain relation and an identified annotation mention. Useful for relating a new mention to a collection of previous mentions, e.g., in coreference resolution.</summary>

**Parent Name:** `Relation`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| cluster |  | org.apache.ctakes.typesystem.type.relation.CollectionTextRelation |  |
| mention |  | org.apache.ctakes.typesystem.type.textsem.IdentifiedAnnotation |  |
</details>

### Episode
<details>
<summary>An annotation within a text span for an Episode.</summary>

**Parent Name:** `Annotation`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| episodeType |  | uima.cas.String |  |
</details>

### DosageCount
<details>
<summary>How many Medication or Procedure Dosage expressions.  e.g. "one" in "one 5 mg tablet twice-a-day for 2 weeks"</summary>

**Parent Name:** `Attribute`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| value |  | uima.cas.String |  |
</details>

### Dose
<details>
<summary>Dose indicates the 'strength' number and unit of a medication or procedure.  e.g. 5 mg, 100 cGy, etc.</summary>

**Parent Name:** `Attribute`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| number |  | uima.cas.String |  |
| unit | the unit of dose measurement | uima.cas.String |  |
</details>

### TotalDose
<details>
<summary>Indicates the total dose number and unit of a medication or procedure.  e.g. Two 5mg tabs = 10mg.</summary>

**Parent Name:** `Attribute`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| number |  | uima.cas.String |  |
| unit | the unit of dose measurement | uima.cas.String |  |
</details>

### Form
<details>
<summary>Form of a medication or procedure.  e.g. tablet, brachytherapy, etc.</summary>

**Parent Name:** `Attribute`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| value |  | uima.cas.String |  |
</details>

### Route
<details>
<summary>Means by which the medication or procedure was taken or administered. e.g. Oral, beam path, etc.</summary>

**Parent Name:** `Attribute`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| value |  | uima.cas.String |  |
</details>

### Frequency
<details>
<summary>How often a Medication or Procedure should occur. e.g., BID or b.i.d. or "twice-a-day" would have a number=2 and unit=day.</summary>

**Parent Name:** `Attribute`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| number |  | uima.cas.String |  |
| unit | The periodic unit used, e.g day, month, hour, etc. | uima.cas.String |  |
</details>

### Duration
<details>
<summary>Amount of time over which a medication or procedure should occur. e.g. 2 weeks</summary>

**Parent Name:** `Attribute`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| number |  | uima.cas.String |  |
| unit | the unit of time measurement. e.g day, month, hour, etc. | uima.cas.String |  |
</details>

### StatusChange
<details>
<summary>Does this Medication or Procedure represent a change in state. e.g. start of use, increase of strength, no change.</summary>

**Parent Name:** `Attribute`


| name | description | rangeTypeName | elementType |
| --- | --- | --- | --- |
| value | Indicates the change status of 'stop', 'start', 'increase', 'decrease', 'noChange', 'boost'. | uima.cas.String |  |
</details>

### DosageCountModifier

No <features> section found.


### DoseModifier

No <features> section found.


### TotalDoseModifier

No <features> section found.


### FormModifier

No <features> section found.


### RouteModifier

No <features> section found.


### FrequencyModifier

No <features> section found.


### DurationModifier

No <features> section found.


### StatusChangeModifier

No <features> section found.
