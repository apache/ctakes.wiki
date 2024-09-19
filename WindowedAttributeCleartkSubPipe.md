>$\textcolor{gray}{\textsf{// Commands and parameters to create a default entity attributes processing sub-pipeline.  This is not a full pipeline. }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Add the Dependency parser for use by cleartk }}$
> <br/>
>$\textcolor{green}{\textsf{addDescription}}$ ClearNLPDependencyParserAE <br/>
>$\textcolor{gray}{\textsf{// Add the Semantic Role Labeler parser for use by cleartk }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ ClearNLPSemanticRoleLabelerAE <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Add the cleartk package for cleartk class lookups }}$
> <br/>
>package org.apache.ctakes.assertion.medfacts.cleartk <br/>
>package org.apache.ctakes.assertion.medfacts.cleartk.windowed <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Add the cleartk attribute engines, logging for them as a block }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ StartFinishLogger LOGGER_NAME=CleartkAnalysisEngine LOGGER_TASK=Assigning Attributes IS_START=true <br/>
>$\textcolor{green}{\textsf{addDescription}}$ PolarityCleartkAnalysisEngineWindowed <br/>
>$\textcolor{green}{\textsf{addDescription}}$ UncertaintyCleartkAnalysisEngineWindowed <br/>
>$\textcolor{green}{\textsf{addDescription}}$ HistoryCleartkAnalysisEngineWindowed <br/>
>$\textcolor{green}{\textsf{addDescription}}$ ConditionalCleartkAnalysisEngineWindowed <br/>
>$\textcolor{green}{\textsf{addDescription}}$ GenericCleartkAnalysisEngineWindowed <br/>
>$\textcolor{green}{\textsf{addDescription}}$ SubjectCleartkAnalysisEngineWindowed <br/>
>$\textcolor{green}{\textsf{add}}$ StartFinishLogger LOGGER_NAME=CleartkAnalysisEngine LOGGER_TASK=Assigning Attributes <br/>
