## Clinical NLP Transformers

### Cnlpt Negation
```mermaid
graph TD;
    subgraph "Complete PBJ Pipeline"
        A[Annotation Engine wrapper for the PbjStarter] --> B[Start 2nd Ctakes Java Pipeline]
        B --> C[Pip Pbj]
        C --> D[Start PBJ Python Pipeline]
        D --> DefaultTokenizerPipeline
        subgraph DefaultTokenizerPipeline[Text Processing]
            E[Discover Sections] --> F[Sentence Detector]
            F --> G[Identify Tokens]
        end
        DefaultTokenizerPipeline --> final
        subgraph final[Finalization]
            H[Create a dictionary lookup] --> I[Send jcas to Artemis Queue]
        end
end
```


***


## Degree-of and location-of relation, events,times, temporal relations, document creation time relations and core 
### (Default Advanced Pipeline)
```mermaid
graph TD;
    A[Clinical Pipeline with degree-of, location-of, events, times, temporal and event-doc creation time relations] --> B[Commands and parameters to create a default coreference processing sub-pipeline.]

```

***

## Pipeline with coreference resolution.
### (Default Coref Pipeline)
```mermaid
graph TD;
    A[Commands and parameters to create a plaintext document processing pipeline with UMLS entity lookup. ] --> B[Commands and parameters to create a default coreference processing sub-pipeline.]

```

***

### Commands and parameters to create a plaintext document processing pipeline with UMLS entity lookup.
## (Default Fast Pipeline)
```mermaid
graph TD;
    A[Load a simple token processin] --> B[Add non-core annotators]
    B --> C[Add Chunkers]
    C --> D[Default fast dictionary lookup]
    D --> E[Add Cleartk Entity Attribute annotators]
    E --> F[Log run time stats and completion]

```

***

### Commands and parameters to create a plaintext document processing pipeline with UMLS entity lookup.
## (Default Fast Pipeline)
```mermaid
graph TD;
    A[Load a simple token processin] --> B[Add non-core annotators]
    B --> C[Add Chunkers]
    C --> D[Default fast dictionary lookup]
    D --> E[Add Cleartk Entity Attribute annotators]
    E --> F[Log run time stats and completion]

```






