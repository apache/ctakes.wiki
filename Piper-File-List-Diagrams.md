## Clinical NLP Transformers

### Cnlpt Negation
```mermaid
graph TD;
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
    A[Start simple token processing] --> B[Add non-core annotators]
    B --> C[Add Chunkers]
    C --> D[Default fast dictionary lookup]
    D --> E[Add Cleartk Entity Attribute annotators]
    E --> F[Log run time stats and completion]

```

***

### Pipeline with degree-of and location-of relations and coreference resolution.
## (Default Relation Coref Pipeline)
```mermaid
graph TD;
    A[Pipeline with degree-of and location-of relations] --> B[Coreference resolution]

```

***

### Clinical Pipeline with degree-of and location-of relations.
## (Default Relation Pipeline)
```mermaid
graph TD;
    A[Default Clinical Pipeline] --> B[degree-of, relation-of Pipeline]

```

***

### Clinical Pipeline with degree-of, location-of, events, times, temporal and event-doc creation time relations.
## (Default Relation Temporal Pipeline)
```mermaid
graph TD;
    A[Clinical Pipeline with degree-of and location-of relations] --> B[events, times, event-event, event-time and event-doc creation time relations]

```

***

### Pipeline with events, times, temporal relations, document creation time relations and coreferences.
## (Default Temporal Coref Pipeline)
```mermaid
graph TD;
    A[Default Temporal pipeline] --> B[Coreference resolution]

```

***

### Clinical Pipeline with events, times, event-event and event-time relations plus event-document creation time relations.
## (Default Temporal Pipeline)
```mermaid
graph TD;
    A[Clinical Pipeline] --> B[events, times, event-event, event-time and event-doc creation time relations]

```


***

### Commands and parameters for a small tokenization pipeline.
## (Default Tokenizer Pipeline)
```mermaid
graph TD;
    A[Annotates Document as a single Section] --> B[Annotates Sentences based upon an OpenNLP model]
    B --> C[Annotates Document Penn TreeBank Tokens]

```

***

### Commands and parameters for a small tokenization pipeline with sections, paragraphs and lists.
## (Full Tokenizer Pipeline)
```mermaid
graph TD;
    A[ Annotate sections by known regex ] --> B[Annotates Sentences based upon an OpenNLP model]
    B --> C[paragraphs are parsed using empty lines as separators]
    C --> D[Fix sentences so that no sentence spans across two or more paragraphs]
    D --> E[Use regular expressions created for the Pitt notes to discover formatted lists and tables]
    E --> F[Fix sentences so that no sentence spans across two or more list entries]
    F --> G[Now we can finally tokenize, tag parts of speech and chunk using adjusted sentences]
```

***

### This is a piper file that will perform initial steps required for running a ctakes-pbj pipeline.
## (Pbj Starter)
```mermaid
graph TD;
    A[ Starting Artemis Broker Instance] --> B[ Pip the dependency packages in case your environment doesn’t have them or needs an update]
    B --> C[Add the Finished Logger for some run statistics]
    C --> D[Force a stop, just in case some external process is trying to stay connected]
```

***

### This is a piper file that will perform final steps required for stopping a ctakes-pbj pipeline.
## (Pbj Starter)
```mermaid
graph TD;
    A[ Stop the Artemis Broker ] --> B[Add the Finished Logger for some run statistics]
    B --> C[Force a stop, just in case some external process is trying to stay connected]
```



