# FhirJsonFileReader

| Parameter name | Parameter description                                                    | Example Values  | Default  | Mandatory |
|----------------|--------------------------------------------------------------------------|-----------------|----------|-----------|
| WriteBanner    | Write a large banner at each major step of the pipeline.                 | yes, no         | no       | false     |
| InputDirectory | Directory for all input files.                                           | directory/path/ |          | true      |
| Encoding       | The character encoding used by the input files.                          | For Sean        | For Sean | false     |
| Extensions     | The extensions of the files that the collection reader will read.        |                 | *        | false     |
| KeepCR         | Keep windows-format carriage return characters at line endings.          |                 |          | false     |
| CRtoSpace      | Change windows-format CR + LF character sequences to LF + <space>.       |                 |          | false     |
| PatientLevel   | The level in the directory hierarchy at which patient identifiers exist. |                 | 1        | false     |
| StripQuotes    | Replace document-enclosing quote characters with space characters.       |                 |          | false     |

# FhirXmlFileReader


| Parameter name | Parameter description                                                    | Example Values  | Default  | Mandatory |
|----------------|--------------------------------------------------------------------------|-----------------|----------|-----------|
| WriteBanner    | Write a large banner at each major step of the pipeline.                 | yes, no         | no       | false     |
| InputDirectory | Directory for all input files.                                           | directory/path/ |          | true      |
| Encoding       | The character encoding used by the input files.                          | For Sean        | For Sean | false     |
| Extensions     | The extensions of the files that the collection reader will read.        |                 | *        | false     |
| KeepCR         | Keep windows-format carriage return characters at line endings.          |                 |          | false     |
| CRtoSpace      | Change windows-format CR + LF character sequences to LF + <space>.       |                 |          | false     |
| PatientLevel   | The level in the directory hierarchy at which patient identifiers exist. |                 | 1        | false     |
| StripQuotes    | Replace document-enclosing quote characters with space characters.       |                 |          | false     |