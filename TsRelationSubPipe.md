>$\textcolor{gray}{\textsf{// Commands and parameters to create a default relation extraction sub-pipeline.  This is not a full pipeline. }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Modifiers. Use addLogged to log start and finish of processing.  There arent default models, so set specifically }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ concurrent.ThreadSafeModifierExtractor classifierJarPath=/org/apache/ctakes/relation/extractor/models/modifier_extractor/model.jar <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Degree of severity, etc. }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ concurrent.ThreadSafeDegreeExtractor classifierJarPath=/org/apache/ctakes/relation/extractor/models/degree_of/model.jar <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Location. }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ concurrent.ThreadSafeLocationExtractor classifierJarPath=/org/apache/ctakes/relation/extractor/models/location_of/model.jar <br/>
