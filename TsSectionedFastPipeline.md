>$\textcolor{gray}{\textsf{// Thread Safe Clinical Pipeline with sectionization, paragraph and list detection }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// set the thread count }}$
> <br/>
>threads 3 <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Advanced Tokenization: Regex sectionization, Paragraphs, Lists }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [TsFullTokenizerPipeline](https://github.com/apache/ctakes/wiki/TsFullTokenizerPipeline) <br/>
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
