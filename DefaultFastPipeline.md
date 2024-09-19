>$\textcolor{gray}{\textsf{// Commands and parameters to create a default plaintext document processing pipeline with UMLS lookup }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Write nice big banners when ctakes starts and finishes. }}$
> <br/>
>$\textcolor{violet}{\textsf{set}}$ WriteBanner=yes <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Load a simple token processing pipeline from another pipeline file }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [DefaultTokenizerPipeline](https://github.com/apache/ctakes/wiki/DefaultTokenizerPipeline) <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Add non-core annotators }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ ContextDependentTokenizerAnnotator <br/>
>$\textcolor{green}{\textsf{addDescription}}$ POSTagger <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Add Chunkers }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [ChunkerSubPipe](https://github.com/apache/ctakes/wiki/ChunkerSubPipe) <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Default fast dictionary lookup }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [DictionarySubPipe](https://github.com/apache/ctakes/wiki/DictionarySubPipe) <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Add Cleartk Entity Attribute annotators }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [AttributeCleartkSubPipe](https://github.com/apache/ctakes/wiki/AttributeCleartkSubPipe) <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Log run time stats and completion }}$
> <br/>
>$\textcolor{green}{\textsf{addLast}}$ util.log.FinishedLogger <br/>
> <br/>
