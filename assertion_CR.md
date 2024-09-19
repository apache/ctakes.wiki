# MiPACQKnowtatorXMLReader

**Reads annotations from MiPACQ schema Knowtator XML files in a directory.**

| Parameter name | Parameter description                                                      | Example Values | Default                                                   | Mandatory |
|----------------|----------------------------------------------------------------------------|----------------|-----------------------------------------------------------|-----------|
| TextDirectory  | directory containing the text files (if DocumentIDs are just filenames)    |                | defaults to assuming that DocumentIDs are full file paths | true      |
| SetDefaults    | whether or not to set default attribute values if no annotation is present | true, false    | true                                                      | false     |