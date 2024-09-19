# CasedAnnotationFinder

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| dictionaries | Dictionaries to use for lookup. |  |  | true |
| lookupVerbs | Use Verb parts of speech for lookup. |  |  | false |
| lookupNouns | Use Noun parts of speech for lookup. |  |  | false |
| lookupAdjectives | Use Adjective parts of speech for lookup. |  |  | false |
| lookupAdverbs | Use Adverb parts of speech for lookup. |  |  | false |
| otherLookups | List of other parts of speech for lookup. |  |  | false |
| minimumSpan | Minimum number of characters for a term. |  |  | false |
| allowWordSkips | Terms may include words that do not match.  So-called loose matching. |  |  | false |
| consecutiveSkips | Number of consecutive non-comma tokens that can be skipped. |  |  | false |
| totalSkips | Number of total tokens that can be skipped. |  |  | false |
| subsume | Subsume contained terms of the same semantic group. |  |  | false |
| subsumeSemantics | Subsume contained terms of the same and certain other semantic groups. |  |  | false |
| reassignSemantics | Reassign Semantic Types (TUIs |  |  | false |
| encoders | Term Encoders with schemas and schema codes. |  |  | true |
