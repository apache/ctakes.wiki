>$\textcolor{gray}{\textsf{// Pipeline for: sections, paragraphs, sentences, lists, entities and attributes, relations, temporal info, coreferences }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// set the thread count }}$
> <br/>
>threads 3 <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Advanced Tokenization: Regex sectionization, BIO Sentence Detector (lumper), Paragraphs, Lists }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [TsFullTokenizerPipeline](https://github.com/apache/ctakes/wiki/TsFullTokenizerPipeline) <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Always need these ... }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ ContextDependentTokenizerAnnotator <br/>
>$\textcolor{green}{\textsf{add}}$ concurrent.ThreadSafePosTagger <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Chunkers }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [TsChunkerSubPipe](https://github.com/apache/ctakes/wiki/TsChunkerSubPipe) <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Default fast dictionary lookup }}$
> <br/>
>$\textcolor{violet}{\textsf{set}}$ minimumSpan=2 <br/>
>$\textcolor{orange}{\textsf{load}}$ [TsDictionarySubPipe](https://github.com/apache/ctakes/wiki/TsDictionarySubPipe) <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Cleartk Entity Attributes (negation, uncertainty, etc.) }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [TsAttributeCleartkSubPipe](https://github.com/apache/ctakes/wiki/TsAttributeCleartkSubPipe) <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Entity Relations (degree/severity, anatomical location) }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [TsRelationSubPipe](https://github.com/apache/ctakes/wiki/TsRelationSubPipe) <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Temporal (event, time, dtr, tlink) }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [TsTemporalSubPipe](https://github.com/apache/ctakes/wiki/TsTemporalSubPipe) <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Coreferences (e.g. patient = he) }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [TsCorefSubPipe](https://github.com/apache/ctakes/wiki/TsCorefSubPipe) <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Html output }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ pretty.html.HtmlTextWriter <br/>
> <br/>
