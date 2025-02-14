### Default Clinical Pipeline
```mermaid
graph TD;
    subgraph Default Clinical Pipeline
        A[Annotation Engine wrapper for the PbjStarter] --> B[add CtakesRunner]
        B --> C[add PythonPipper]
        C --> D[add PythonRunner]
        D --> E[load DefaultTokenizerPipeline]
        E --> F[load DictionarySubPipe]
        F --> G[add PbjmsSender]
    end
```