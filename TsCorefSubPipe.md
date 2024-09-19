>$\textcolor{gray}{\textsf{// Commands and parameters to create a default coreference processing sub-pipeline.  This is not a full pipeline. }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// A Dependency Parser is necessary, but is usually added for assertion so dont add one here }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Constituency Parser adds Terminal Treebank Nodes, needed to create Markables }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ concurrent.ThreadSafeConstituencyParser <br/>
> <br/>
>$\textcolor{green}{\textsf{add}}$ DeterministicMarkableAnnotator <br/>
>$\textcolor{green}{\textsf{addDescription}}$ concurrent.ThreadSafeMarkableSalienceAnnotator /org/apache/ctakes/temporal/models/salience/model.jar <br/>
>$\textcolor{green}{\textsf{addDescription}}$ concurrent.ThreadSafeMentionClusterCoreferencer /org/apache/ctakes/coreference/models/mention-cluster/model.jar <br/>
