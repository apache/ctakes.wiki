>$\textcolor{gray}{\textsf{// Commands and parameters to create a default entity attributes processing sub-pipeline.  This is not a full pipeline. }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Add the Dependency parser for use by SubjectCleartkAnalysisEngine. }}$
> <br/>
>$\textcolor{gray}{\textsf{//   If you remove the Subject annotator you might be able to remove the dependency parser. }}$
> <br/>
>$\textcolor{green}{\textsf{addDescription}}$ ClearNLPDependencyParserAE <br/>
>$\textcolor{gray}{\textsf{// Add the Semantic Role Labeler parser for use by cleartk. }}$
> <br/>
>$\textcolor{gray}{\textsf{// Not necessary for assertion anymore, but it is used for temporal, coref, and others so be careful removing this. }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ ClearNLPSemanticRoleLabelerAE <br/>
> <br/>
>$\textcolor{green}{\textsf{addDescription}}$ PolarityCleartkAnalysisEngine <br/>
>$\textcolor{green}{\textsf{addDescription}}$ UncertaintyCleartkAnalysisEngine <br/>
>$\textcolor{green}{\textsf{addDescription}}$ HistoryCleartkAnalysisEngine <br/>
>$\textcolor{green}{\textsf{addDescription}}$ ConditionalCleartkAnalysisEngine <br/>
>$\textcolor{green}{\textsf{addDescription}}$ GenericCleartkAnalysisEngine <br/>
>$\textcolor{green}{\textsf{addDescription}}$ SubjectCleartkAnalysisEngine <br/>
