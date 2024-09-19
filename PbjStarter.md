>$\textcolor{gray}{\textsf{//  This is a piper file that will perform initial steps required for running a ctakes-pbj pipeline. }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  This piper will start the Apache Artemis broker pointed to by the -a parameter on the command line. }}$
> <br/>
>$\textcolor{gray}{\textsf{//  It will pause for 5 seconds to allow artemis to fully launch. }}$
> <br/>
>$\textcolor{gray}{\textsf{//  This piper will then pip the python package requirements for ctakes-pbj }}$
> <br/>
>$\textcolor{gray}{\textsf{//  in an environment pointed to by the -v parameter on the command line. }}$
> <br/>
>$\textcolor{gray}{\textsf{//  To skip the step of runnning a pip of ctakes-pbj, set --pipPbj to no }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Set the command line parameter -a to accept the directory of the Artemis broker. }}$
> <br/>
>$\textcolor{violet}{\textsf{cli}}$ ArtemisBroker=a <br/>
>$\textcolor{gray}{\textsf{// Set the command line parameter -v to accept the directory of the Python environment. }}$
> <br/>
>$\textcolor{violet}{\textsf{cli}}$ VirtualEnv=v <br/>
> <br/>
>$\textcolor{violet}{\textsf{cli}}$ PipPbj=pipPbj <br/>
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Write nice big banners when ctakes starts and finishes. }}$
> <br/>
>$\textcolor{violet}{\textsf{set}}$ WriteBanner=yes <br/>
> <br/>
>$\textcolor{gray}{\textsf{// }}$
> <br/>
>$\textcolor{gray}{\textsf{// Start the Artemis broker and pause 5 seconds. }}$
> <br/>
>$\textcolor{gray}{\textsf{// }}$
> <br/>
>$\textcolor{gray}{\textsf{// Important: You must create an Artemis Broker before running. }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// The ArtemisBroker must point to the directory of the broker that you create. }}$
> <br/>
>$\textcolor{gray}{\textsf{// }}$
> <br/>
> <br/>
>$\textcolor{green}{\textsf{add}}$ ArtemisStarter Pause=5 <br/>
> <br/>
>$\textcolor{gray}{\textsf{// }}$
> <br/>
>$\textcolor{gray}{\textsf{// pip the dependency packages in case your environment doesnt have them or needs an update. }}$
> <br/>
>$\textcolor{gray}{\textsf{// }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ PbjPipper <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Add the Finished Logger for some run statistics. }}$
> <br/>
>$\textcolor{green}{\textsf{addLast}}$ util.log.FinishedLogger <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Force a stop, just in case some external process is trying to stay connected. }}$
> <br/>
>$\textcolor{green}{\textsf{addLast}}$ ExitForcer Pause=3 <br/>
