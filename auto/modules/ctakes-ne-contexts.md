# ctakes-ne-contexts
> 

The context annotator provides a mechanism for examining the context of existing annotations, finding 
events of interest in the context, and acting on those events in some way.  The negation and status 
annotators both take advantage of this infrastructure by examining the context of named entities 
(e.g. disorders and findings) to see if they should be considered as negated (e.g. "no chest pain") 
or if their status should be modified (e.g. "myocardial infarction" should have status "history of").
In fact, the "negation annotator" is really just the context annotator configured to deal with negations.
Similarly, the "status annotator" is the context annotator configured to identify the status of named entities.  
To better understand the context annotator code you should start by reading the javadocs for the class 
```org.apache.ctakes.necontexts.ContextAnnotator.java```.  It provides a nice conceptual overview of how the code works.  

> 
[Piper Files](#Piper-Files)


---
## Piper Files

### Ne Contexts Sub Pipe
<details>
<summary> Partial pipeline to add assertion (e.g. negation, uncertainty) attributes based upon context.</summary>

[Ne Contexts Sub Pipe](https://github.com/apache/ctakes/blob/main/ctakes-ne-contexts/src/user/resources/org/apache/ctakes/ne/contexts/pipeline/NeContextsSubPipe.piper)  

> $\textcolor{gray}{\textsf{// Partial pipeline to add assertion (e.g. negation, uncertainty) attributes based upon context. }}$<br>
> $\textcolor{gray}{\textsf{//  This is not a full pipeline. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add the context annotator for simple annotation properties }}$<br>
> $\textcolor{gray}{\textsf{// The default call sets it to detect negation }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{ContextAnnotator}}$<br>
> $\textcolor{gray}{\textsf{// It can also detect Status if you change some parameters from the defaults }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{ContextAnnotator}}$ $\textcolor{purple}{\textsf{ContextAnalyzerClass}}$= $\textcolor{violet}{\textsf{org.apache.ctakes.necontexts.status.StatusContextAnalyzer}}$ $\textcolor{purple}{\textsf{ContextHitConsumerClass}}$= $\textcolor{violet}{\textsf{org.apache.ctakes.necontexts.status.StatusContextHitConsumer}}$ $\textcolor{purple}{\textsf{MaxLeftScopeSize}}$= $\textcolor{violet}{\textsf{10}}$ $\textcolor{purple}{\textsf{MaxRightScopeSize}}$= $\textcolor{violet}{\textsf{10}}$<br>
</details>


