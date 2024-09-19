>$\textcolor{gray}{\textsf{// Clinical Pipeline with sectionization, paragraph and list detection }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Advanced Tokenization: Regex sectionization, Paragraphs, Lists }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [FullTokenizerPipeline](https://github.com/apache/ctakes/wiki/FullTokenizerPipeline) <br/>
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
