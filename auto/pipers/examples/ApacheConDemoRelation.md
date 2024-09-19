>$\textcolor{gray}{\textsf{// use the standard tokenizer pipeline: }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [DefaultTokenizerPipeline](https://github.com/apache/ctakes/wiki/DefaultTokenizerPipeline) <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Always need these ... }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ ContextDependentTokenizerAnnotator <br/>
>$\textcolor{green}{\textsf{add}}$ POSTagger <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Chunkers }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [ChunkerSubPipe](https://github.com/apache/ctakes/wiki/ChunkerSubPipe) <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Default fast dictionary lookup }}$
> <br/>
>$\textcolor{gray}{\textsf{//set minimumSpan=2 }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [DictionarySubPipe](https://github.com/apache/ctakes/wiki/DictionarySubPipe) <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Cleartk Entity Attributes (negation, uncertainty, etc.) }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [AttributeCleartkSubPipe](https://github.com/apache/ctakes/wiki/AttributeCleartkSubPipe) <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Location. }}$
> <br/>
>$\textcolor{gray}{\textsf{//add LocationOfRelationExtractorAnnotator classifierJarPath=/org/apache/ctakes/relationextractor/models/location_of/model.jar }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Temporal (event, time, dtr, tlink) }}$
> <br/>
>$\textcolor{gray}{\textsf{//load TemporalSubPipe }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Coreferences (e.g. patient = he) }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [CorefSubPipe](https://github.com/apache/ctakes/wiki/CorefSubPipe) <br/>
> <br/>
>$\textcolor{green}{\textsf{add}}$ ApacheConCorefWriter <br/>
