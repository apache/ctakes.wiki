>$\textcolor{gray}{\textsf{// Commands and parameters to create a default entity attributes processing sub-pipeline.  This is not a full pipeline. }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Add the context annotator for simple annotation properties }}$
> <br/>
>$\textcolor{gray}{\textsf{// The default call sets it to detect negation }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ ContextAnnotator <br/>
>$\textcolor{gray}{\textsf{// It can also detect Status if you change some parameters from the defaults }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ ContextAnnotator ContextAnalyzerClass=org.apache.ctakes.necontexts.status.StatusContextAnalyzer ContextHitConsumerClass=org.apache.ctakes.necontexts.status.StatusContextHitConsumer MaxLeftScopeSize=10 MaxRightScopeSize=10 <br/>
