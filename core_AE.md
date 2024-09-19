# BsvRegexSectionizer

**Annotates Document Sections by detecting Section Headers using Regular Expressions provided in a Bar-Separated-Value (BSV) File.**

| Parameter name | Parameter description                                                                        | Example Values | Default                                                 | Mandatory |
|----------------|----------------------------------------------------------------------------------------------|----------------|---------------------------------------------------------|-----------|
| SectionsBsv    | path to a BSV file containing a list of regular expressions and corresponding section types. |                | org/apache/ctakes/core/sections/DefaultSectionRegex.bsv | true      |
| TagDividers    | True if lines of divider characters ____ , ---- , === should divide sections                 | true, false    | true                                                    | false     |

# CDASegmentAnnotator

**Annotates Document Sections by detecting Section Headers using Regular Expressions provided in a File.**

| Parameter name | Parameter description                                  | Example Values     | Default                                                              | Mandatory |
|----------------|--------------------------------------------------------|--------------------|----------------------------------------------------------------------|-----------|
| sections_file  | Path to File that contains the section header mappings | directory/path.txt | src/user/resources/org/apache/ctakes/core/sections/ccda_sections.txt | false     |

# CommandRunner

| Parameter name | Parameter description                     | Example Values | Default | Mandatory |
|----------------|-------------------------------------------|----------------|---------|-----------|
| SetJavaHome    | Set JAVA_HOME to the Java running cTAKES. | yes, no        | yes     | false     |
| Command        | A full command line to be executed. Make sure to quote. |  copy sourceFile destFile , cp sourceFile destFile   |  | N/A     |
| CommandDir     | The Command Executable's directory.                     |                   | VirtualEnv              | false     |
| WorkingDir     | The Working Directory directory.                        | directory/path/   |                         | false     |
| PerDoc         | yes to run the command once per document.               |                   | no                      | false     |
| Log            | A name for the streaming logger.                        |     For Sean      | pip                     | false     |
| LogFile        | File to which cTAKES Log output should be sent.         |     For Sean      |                         | false     |
| OutputDirectory| Directory for all output files.                         |  directory/path/  |                         |           |           
| Pause          | Pause for some seconds.                                 | 0 , 3, 10         |             0           | false     |
| Wait           | Wait for the process to finish.                         | yes, no.          | yes                     | false     |

# CopyAnnotator

**Copies document text and all annotations into a new JCas.**

| Parameter name | Parameter description                                                                   | Example Values | Default | Mandatory |
|----------------|-----------------------------------------------------------------------------------------|----------------|---------|-----------|
| srcObjClass    | Name of source class                                                                    |                |         | true      |
| destObjClass   | Name of destination class                                                               |                |         | true      |
| dataBindMap    | Mapping between source methods and destination methods in a bar ("\|") separated format |                |         | true      |

# CtakesRunner

**Starts a new instance of cTAKES with the given piper parameters.**

| Parameter name | Parameter description                 | Example Values | Default | Mandatory |
|----------------|---------------------------------------|----------------|---------|-----------|
| Pipeline       | Piper parameters. Make sure to quote. |                |         | true      |
| LogFile         | File to which cTAKES Log output should be sent. | directory/path/filename.txt , filename.tx | For Sean | false     |
| OutputDirectory | Directory for all output files.                 | directory/path/                           |          |           |
| Pause           | Pause for some seconds.                         | 0, 3, 10                                  | 0        | false     |
| Wait            | Wait for the process to finish.                 | yes , no                                  | no       | false     |

# ExitForcer

**Forcibly Exits cTAKES.  Use only at the end of a pipeline.**

| Parameter name  | Parameter description                           | Example Values                            | Default  | Mandatory |
|-----------------|-------------------------------------------------|-------------------------------------------|----------|-----------|
| Pause           | Pause for some seconds.                         | 0, 3, 10                                  | 0        | false     |
| Wait            | Wait for the process to finish.                 | yes , no                                  | no       | false     |


# LabValueFinder

**Associates Lab Mentions with values.**

| Parameter name | Parameter description                         | Example Values   |  Default |  Mandatory |
|----------------|-----------------------------------------------|------------------|----------|------------|
| allSections    | Use all Annotatable sections.                 |                  | true     | false      |
| sections       | Annotatable sections                          |                  | {}       | false      |
| valueWords     | Words indicating values                       |                  | {}       | false      |
| maxLineCount   | Maximum newlines between lab and value        |                  |          | false      |
| labTUIs        | TUIs indicating lab measurements              |                  | {}       | true       |
| excludeCUIs    | CUIs not indicating specific lab measurements | {string, string} |          | false      |
| useDrugs       | Use Medications in addition to Labs.          | true, false      | false    | false      |


# ListAnnotator

**Annotates formatted List Sections by detecting them using Regular Expressions provided in an input File.**

| Parameter name  | Parameter description                                                                 | Example Values  |  Default                                         |  Mandatory |
|-----------------|---------------------------------------------------------------------------------------|-----------------|--------------------------------------------------|------------|
| LIST_TYPES_PATH | path to a file containing a list of regular expressions and corresponding list types. |                 | org/apache/ctakes/core/list/DefaultListRegex.bsv | true       |

# Paragraph Annotator

**Annotates Paragraphs by detecting them using Regular Expressions provided in an input File or by empty text lines.**

| Parameter name       | Parameter description                                                                      | Example Values  |  Default                                     |  Mandatory |
|----------------------|--------------------------------------------------------------------------------------------|-----------------|----------------------------------------------|------------|
| PARAGRAPH_TYPES_PATH | path to a file containing a list of regular expressions and corresponding paragraph types. |                 | Default Paragraph\|\|(?:(?:[\t ]*\r?\n){2,}) | false      |

# PausableFileLoggerAE

| Parameter name | Parameter description                         | Example Values   |  Default |  Mandatory |
|----------------|-----------------------------------------------|------------------|----------|------------|
| Log            | A name for the streaming logger.                        |     For Sean      | pip                     | false     |
| LogFile        | File to which cTAKES Log output should be sent.         |     For Sean      |                         | false     |
| OutputDirectory| Directory for all output files.                         |  directory/path/  |                         |           |           
| Pause          | Pause for some seconds.                                 | 0 , 3, 10         |             0           | false     |
| Wait           | Wait for the process to finish.                         | yes, no.          | yes                     | false     |

# PiperFileRunEngine

**Analysis Engine that executes the PiperFileRunner.  Kludge for desc files (CPE).**


| Parameter name | Parameter description                                      | Example Values  |  Default |  Mandatory |
|----------------|------------------------------------------------------------|-----------------|----------|------------|
| PiperParams    | Command Line Parameters normally used to run a piper file. |                 |          | true       |

# RegexSectionizer

**Annotates Document Sections by detecting Section Headers using Regular Expressions.**

| Parameter name | Parameter description                                                        | Example Values  |  Default |  Mandatory |
|----------------|------------------------------------------------------------------------------|-----------------|----------|------------|
| TagDividers    | True if lines of divider characters ____ , ---- , === should divide sections | true, false     | true     | false      |


# Sentence Detector

**Annotates Sentences based upon an OpenNLP model.**

| Parameter name    | Parameter description                | Example Values  |  Default                                                  |  Mandatory |
|-------------------|--------------------------------------|-----------------|-----------------------------------------------------------|------------|
| SegmentsToSkip    | Set of segments that can be skipped  |                 |                                                           | false      |
| SentenceModelFile | Path to sentence detector model file |                 | org/apache/ctakes/core/models/sentdetect/sd-med-model.zip | true       |


# Prose Sentence Detector

**Sentence detector that uses B I O for determination. Useful for documents in which newlines may not indicate sentence boundaries.**

| Parameter name       | Parameter description | Example Values  |  Default |  Mandatory |
|----------------------|-----------------------|-----------------|----------|------------|
| FeatureConfiguration |                       |                 |          | false      |
| TokenFilename        |                       |                 |          | false      |


# SHARPKnowtatorXMLReader

**Reads annotations from SHARP schema Knowtator XML files in a directory.**

| Parameter name | Parameter description | Example Values | Default | Mandatory
| --- | --- | --- | --- | --- |
| TextDirectory | directory containing the text files (if DocumentIDs are just filenames |  | defaults to assuming that DocumentIDs are full file paths | false |
| SetDefaults | whether or not to set default attribute values if no annotation is present |  |  | true |


# SimpleSegmentAnnotator

**Annotates Document as a single Section.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| SegmentID | Name to give to all segments |  |  | false |

# StartFinishLogger

**Simple Annotator to place before and after other annotators that do not Log their Start and Finish.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| LOGGER_NAME | provides the full name of the Annotator Engine for which start / end logging should be done. |  |  | true |
| LOGGER_TASK | provides the descriptive purpose of the Annotator Engine for which start / end logging should be done. |  |  | false |
| IS_START | indicates whether this should log a start. |  |  | false |


# TokenizerAnnotatorPTB.java

**Annotates Document Penn TreeBank Tokens.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| SegmentsToSkip | Set of segments that can be skipped |  |  | false |











