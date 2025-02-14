### Cnlpt_Negation
```mermaid
graph TD;
    subgraph Example piper file that will spin up a complete pbj pipeline.
        A[Annotation Engine wrapper for the PbjStarter] --> B[add CtakesRunner]
        B --> C[add PythonPipper]
        C --> D[add PythonRunner]
        D --> E[load DefaultTokenizerPipeline]
        E --> F[load DictionarySubPipe]
        F --> G[add PbjmsSender]
    end
```