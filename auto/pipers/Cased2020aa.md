>$\textcolor{gray}{\textsf{// Load a simple token processing pipeline from another pipeline file }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [DefaultTokenizerPipeline](https://github.com/apache/ctakes/wiki/DefaultTokenizerPipeline) <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Add non-core annotators }}$
> <br/>
>$\textcolor{green}{\textsf{addDescription}}$ POSTagger <br/>
> <br/>
>$\textcolor{gray}{\textsf{// New case-sensitive dictionary lookup }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [cased_2020aa_2](https://github.com/apache/ctakes/wiki/cased_2020aa_2) <br/>
>$\textcolor{green}{\textsf{add}}$ CasedAnnotationFinder <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Simple writer for Demo }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ ApacheConAnnotationWriter <br/>
