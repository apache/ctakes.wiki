>$\textcolor{gray}{\textsf{// Commands and parameters to create a default plaintext document processing pipeline with UMLS lookup }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// set the thread count }}$
> <br/>
>threads 3 <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Load a simple token processing pipeline from another pipeline file }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [TsDefaultTokenizerPipeline](https://github.com/apache/ctakes/wiki/TsDefaultTokenizerPipeline) <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Add non-core annotators }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ ContextDependentTokenizerAnnotator <br/>
>$\textcolor{green}{\textsf{addDescription}}$ POSTagger <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Add Chunkers }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [TsChunkerSubPipe](https://github.com/apache/ctakes/wiki/TsChunkerSubPipe) <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Default fast dictionary lookup }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [TsDictionarySubPipe](https://github.com/apache/ctakes/wiki/TsDictionarySubPipe) <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Add Cleartk Entity Attribute annotators }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [TsAttributeCleartkSubPipe](https://github.com/apache/ctakes/wiki/TsAttributeCleartkSubPipe) <br/>
