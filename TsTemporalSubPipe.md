>$\textcolor{gray}{\textsf{// Commands and parameters to create a default temporal processing sub-pipeline.  This is not a full pipeline. }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Generic Events.  Use addDescription and let the EventAnnotator set itself up with defaults. }}$
> <br/>
>$\textcolor{green}{\textsf{addDescription}}$ concurrent.ThreadSafeEventAnnotator <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Times.  Use addLogged to log start and finish of processing.  There arent default models, so set specifically }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ concurrent.ThreadSafeBackTimeAnnotator classifierJarPath=/org/apache/ctakes/temporal/models/timeannotator/model.jar <br/>
> <br/>
>$\textcolor{gray}{\textsf{// DocTimeRel: the relation bin for Events to the Document Creation Time. }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ concurrent.ThreadSafeDocTimeRelAnnotator classifierJarPath=/org/apache/ctakes/temporal/models/doctimerel/model.jar <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Event - Time binary relations. }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ concurrent.ThreadSafeEventTimeRelAnnotator classifierJarPath=/org/apache/ctakes/temporal/models/eventtime/model.jar <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Event - Event binary relations. }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ concurrent.ThreadSafeEventEventRelAnnotator classifierJarPath=/org/apache/ctakes/temporal/models/eventevent/model.jar <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Need to improve.  Generic Events (head words) should be replaced by overlapping subclasses with relations adjusted. }}$
> <br/>
>$\textcolor{gray}{\textsf{//add FullTemporalExtractionPipeline.CopyPropertiesToTemporalEventAnnotator }}$
> <br/>
