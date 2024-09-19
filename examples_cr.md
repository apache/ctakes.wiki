# ApacheConDemoReader 

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| WriteBanner | Write a large banner at each major step of the pipeline. |  |  | false |
| InputDirectory | Directory for all input files. |  |  | true |
| Encoding | The character encoding used by the input files. |  |  | false |
| Extensions | The extensions of the files that the collection reader will read. |  |  | false |
| KeepCR | Keep windows-format carriage return characters at line endings. This will only keep existing characters |  |  | false |
| CRtoSpace | Change windows-format CR + LF character sequences to LF + <Space>. |  |  | false |
| PatientLevel | The level in the directory hierarchy at which patient identifiers exist. Default value is 1; directly under root input directory. |  |  | false |
| StripQuotes | Replace document-enclosing quote characters with space characters. |  |  | false |


# LetterColumnReader 

**Build Patient document text from columnar Letter text.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| WriteBanner | Write a large banner at each major step of the pipeline. |  |  | false |
| InputDirectory | Directory for all input files. |  |  | true |
| Encoding | The character encoding used by the input files. |  |  | false |
| Extensions | The extensions of the files that the collection reader will read. |  |  | false |
| KeepCR | Keep windows-format carriage return characters at line endings. This will only keep existing characters |  |  | false |
| CRtoSpace | Change windows-format CR + LF character sequences to LF + <Space>. |  |  | false |
| PatientLevel | The level in the directory hierarchy at which patient identifiers exist. Default value is 1; directly under root input directory. |  |  | false |
| StripQuotes | Replace document-enclosing quote characters with space characters. |  |  | false |