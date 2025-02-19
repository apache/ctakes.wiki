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