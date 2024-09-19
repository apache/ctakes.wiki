>$\textcolor{gray}{\textsf{// Commands and parameters to create a default entity attributes processing sub-pipeline.  This is not a full pipeline. }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Add the Dependency parser for use by cleartk }}$
> <br/>
>$\textcolor{green}{\textsf{addDescription}}$ concurrent.ThreadSafeClearNlpDepParser <br/>
>$\textcolor{gray}{\textsf{// Add the Semantic Role Labeler parser for use by cleartk }}$
> <br/>
>$\textcolor{green}{\textsf{addDescription}}$ concurrent.ThreadSafeClearNlpSemRoleLabeler <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Add the cleartk package for cleartk class lookups }}$
> <br/>
>package org.apache.ctakes.assertion.medfacts.cleartk <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Add the cleartk attribute engines, logging for them as a block }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ StartFinishLogger LOGGER_NAME=CleartkAnalysisEngine LOGGER_TASK=Assigning Attributes IS_START=true <br/>
>$\textcolor{green}{\textsf{addDescription}}$ PolarityCleartkAnalysisEngine <br/>
>$\textcolor{green}{\textsf{addDescription}}$ UncertaintyCleartkAnalysisEngine <br/>
>$\textcolor{green}{\textsf{addDescription}}$ HistoryCleartkAnalysisEngine <br/>
>$\textcolor{green}{\textsf{addDescription}}$ ConditionalCleartkAnalysisEngine <br/>
>$\textcolor{green}{\textsf{addDescription}}$ GenericCleartkAnalysisEngine <br/>
>$\textcolor{green}{\textsf{addDescription}}$ SubjectCleartkAnalysisEngine <br/>
>$\textcolor{green}{\textsf{add}}$ StartFinishLogger LOGGER_NAME=CleartkAnalysisEngine LOGGER_TASK=Assigning Attributes <br/>
