# CuiCountFileWriter

**Writes a two-column BSV file containing CUIs and their total counts in a document.** 

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| OutputDirectory | Directory for all output files. |  |  | false |


# CuiListFileWriter

**Writes a list of CUIs, covered text and preferred text to files.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| OutputDirectory | Directory for all output files. |  |  | true |
| SubDirectory| SubDirectory for files. |  |  | false |


# CuiLookupLister

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| OutputDirectory | Directory for all output files. |  |  | true |
| SubDirectory| SubDirectory for files. |  |  | false |


# FileTreeXmiWriter

**Writes XMI files with full representation of input text and all extracted information.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| OutputDirectory | Directory for all output files. |  |  | true |
| SubDirectory| SubDirectory for files. |  |  | false |

# MedicationTableFileWriter
**Writes a table of Medication information to file, sorted by character index.**
| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| TableType | Type of Table to write to File. Possible values are: BSV |  |  | false |
| OutputDirectory | Directory for all output files. |  |  | true |
| SubDirectory| SubDirectory for files. |  |  | false |

# SemanticTableFileWriter
**Writes a table of Annotation information to file, grouped by Semantic Type.**
| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| TableType | Type of Table to write to File. Possible values are: BSV |  |  | false |
| OutputDirectory | Directory for all output files. |  |  | true |
| SubDirectory| SubDirectory for files. |  |  | false |

# TextSpanWriter

**Writes BSV files with original text for extracted annotations and their span offsets.**
| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| OutputDirectory | Directory for all output files. |  |  | true |
