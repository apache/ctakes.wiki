>$\textcolor{gray}{\textsf{// Advanced Tokenization: Regex sectionization, BIO Sentence Detector(lumper), Paragraphs,Lists }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [AdvancedTokenizerPipeline.piper](https://github.com/apache/ctakes/wiki/AdvancedTokenizerPipeline.piper) <br/>
>$\textcolor{green}{\textsf{add}}$ ContextDependentTokenizerAnnotator <br/>
>$\textcolor{green}{\textsf{add}}$ POSTagger <br/>
>$\textcolor{gray}{\textsf{// Chunkers }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [ChunkerSubPipe.piper](https://github.com/apache/ctakes/wiki/ChunkerSubPipe.piper) <br/>
>$\textcolor{gray}{\textsf{// Default fast dictionary lookup }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [DictionarySubPipe.piper](https://github.com/apache/ctakes/wiki/DictionarySubPipe.piper) <br/>
>$\textcolor{green}{\textsf{add}}$ org.apache.ctakes.drugner.ae.DrugMentionAnnotator <br/>
>$\textcolor{gray}{\textsf{// Cleartk Entity Attributes }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [AttributeCleartkSubPipe.piper](https://github.com/apache/ctakes/wiki/AttributeCleartkSubPipe.piper) <br/>
>$\textcolor{gray}{\textsf{// Temporal }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [TemporalSubPipe.piper](https://github.com/apache/ctakes/wiki/TemporalSubPipe.piper) <br/>
>$\textcolor{gray}{\textsf{// Coreferences }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [CorefSubPipe.piper](https://github.com/apache/ctakes/wiki/CorefSubPipe.piper) <br/>
>$\textcolor{green}{\textsf{add}}$ ContextAnnotator <br/>
>$\textcolor{green}{\textsf{add}}$ LabValueFinder <br/>
