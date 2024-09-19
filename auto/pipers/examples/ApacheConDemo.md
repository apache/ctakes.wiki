> $\textcolor{gray}{\textsf{// Run using -p ApacheConDemo -i org/apache/ctakes/examples/notes/apache_con -o {your output directory} }}$
> <br/>
> <br/>
> $\textcolor{gray}{\textsf{// Use our simple extension of AbstractFileTreeReader. }}$
> <br/>
> reader ApacheConDemoReader <br/>
> <br/>
> $\textcolor{gray}{\textsf{// Load a simple token processing pipeline from another pipeline file. }}$
> <br/>
> $\textcolor{orange}{\textsf{load}}$ [DefaultTokenizerPipeline](https://github.com/apache/ctakes/wiki/DefaultTokenizerPipeline) <br/>
> <br/>
> $\textcolor{gray}{\textsf{// Add non-core annotators. }}$
> <br/>
> $\textcolor{green}{\textsf{add}}$ ContextDependentTokenizerAnnotator <br/>
> $\textcolor{green}{\textsf{addDescription}}$ POSTagger <br/>
> <br/>
> $\textcolor{gray}{\textsf{// Add Chunkers. }}$
> <br/>
> $\textcolor{orange}{\textsf{load}}$ [ChunkerSubPipe](https://github.com/apache/ctakes/wiki/ChunkerSubPipe) <br/>
> <br/>
> $\textcolor{gray}{\textsf{//load DictionarySubPipe }}$
> <br/>
> <br/>
> $\textcolor{gray}{\textsf{// Use the new case sensitive dictionary lookup. }}$
> <br/>
> $\textcolor{orange}{\textsf{load}}$ [cased_2020aa](https://github.com/apache/ctakes/wiki/cased_2020aa) <br/>
> $\textcolor{green}{\textsf{add}}$ CasedAnnotationFinder <br/>
> <br/>
> $\textcolor{gray}{\textsf{// Add Cleartk Entity Attribute annotators. }}$
> <br/>
> $\textcolor{orange}{\textsf{load}}$ [AttributeCleartkSubPipe](https://github.com/apache/ctakes/wiki/AttributeCleartkSubPipe) <br/>
> <br/>
> $\textcolor{gray}{\textsf{// Html output }}$
> <br/>
> $\textcolor{green}{\textsf{add}}$ html.HtmlTextWriter SubDirectory=HTML <br/>
> <br/>
> $\textcolor{gray}{\textsf{// Use our simple extension of AbstractJCasFileWriter. }}$
> <br/>
> $\textcolor{gray}{\textsf{//add ApacheConDemoWriter }}$
> <br/>
> <br/>
> $\textcolor{gray}{\textsf{// Log run time stats and completion. }}$
> <br/>
> $\textcolor{green}{\textsf{add}}$ util.log.FinishedLogger <br/>
