# Chunker

**Annotator that generates chunks of any kind as specified by the chunker model and the chunk creator.**

| Parameter name    | Parameter description                 | Example Values | Default                                            | Mandatory |
|-------------------|---------------------------------------|----------------|----------------------------------------------------|-----------|
| ChunkerModelFile  | Model file for OpenNLP chunker        |                | org/apache/ctakes/chunker/models/chunker-model.zip | false     |
| ChunkCreatorClass | The class that will create the chunks |                | org.apache.ctakes.chunker.ae.DefaultChunkCreator   | false     |