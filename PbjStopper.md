>$\textcolor{gray}{\textsf{//  This is a piper file that will perform final steps required for stopping a ctakes-pbj pipeline. }}$
> <br/>
>$\textcolor{gray}{\textsf{// Add load PbjStopper to the end of your piper file. }}$
> <br/>
>$\textcolor{gray}{\textsf{//  This piper will stop the Apache Artemis broker pointed to by the -a parameter on the command line. }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Set the command line parameter -a to accept the directory of the Artemis installation. }}$
> <br/>
>$\textcolor{violet}{\textsf{cli}}$ ArtemisBroker=a <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Stop the Artemis Broker }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ ArtemisStopper <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Add the Finished Logger for some run statistics. }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ util.log.FinishedLogger <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Force a stop, just in case some external process is trying to stay connected. }}$
> <br/>
>$\textcolor{green}{\textsf{addLast}}$ ExitForcer Pause=3 <br/>
