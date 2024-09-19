# CopyCoreferenceRelations 

**Sets Modality based upon context.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| GoldViewName | View containing gold standard annotations |  |  | false |
| Dropout |  |  |  | false |


# CoreferenceChainScoringOutput 

**Writes scores of system coreference chains compared to chains in a Gold View.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| OutputDirectory | Name of chain file in CoNLL format |  |  | true |
| Config | Descriptive string representing configuration of this run |  |  | true |
| GoldViewName | Name of gold view in jcas |  |  | false |
| Append | Whether output should be appended or newly created |  |  | true |


# EventCoreferenceAnnotator 

**Annotates Event Coreferences.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| SentenceDistance | Number of sentences allowed between coreferent mentions |  |  | false |
| PararaphSimilarity | Similarity required to pair paragraphs for coreference |  |  | false |
| ScoreAllPairs | Whether to score all pairs (as in a feature detector |  |  | false |


# MentionClusterCoreferenceAnnotator 

**Coreference annotator using mention-synchronous paradigm.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| ProbabilityOfKeepingANegativeExample | probability that a negative example should be retained for training |  |  | false |
| UseExistingEncoders | Whether to use encoders in output directory during data writing; if we are making multiple calls |  |  | false |
| SingleDocument | Specify that coreferences should be sought for a single document. |  | true | false |


# MentionClusterRankingCoreferenceAnnotator 

**Coreference annotator using mention-synchronous paradigm.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| ProbabilityOfKeepingANegativeExample | probability that a negative example should be retained for training |  |  | false |


# MipacqMarkableCreator 

**Annotates Markables using a word list.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| modalAdj |  |  | org/apache/ctakes/coreference/modalAdjs.txt | false |
| cogVeds |  |  | org/apache/ctakes/coreference/cogVeds.txt | false |
| otherVerbs |  |  | org/apache/ctakes/coreference/otherVerbs.txt | false |


# MipacqMarkablePairGenerator 

**Pairs Markables using a stop word list.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| StopFile |  |  | org/apache/ctakes/coreference/models/stop.txt | false |


# MipacqSvmChainCreator 

**Creates Coreferences using a Simple Vector Machine.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| StopWords |  |  | org/apache/ctakes/coreference/models/stop.txt | false |
| FragsFile |  |  | org/apache/ctakes/coreference/models/frags.txt | false |
| ModelFile |  |  | org/apache/ctakes/coreference/models/ne.mayo.rbf.model | false |


# PatientScoringWriter 

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| OutputDirectory | Name of chain file in CoNLL format |  |  | true |
| Config | Descriptive string representing configuration of this run |  |  | true |


# ThymeAnaforaCrossDocCorefXmlReader 

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| XmlDirectory | Directory containing cross-document coreference annotations |  |  | true |
| IsTraining | Whether this reader is being called at training or test time, and thus whether gold annotations should be put in document or gold CAS |  |  | true |
