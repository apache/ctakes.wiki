>$\textcolor{gray}{\textsf{//  This piper file just listens to a queue and saves cas information to output files. }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Get cas from Artemis. }}$
> <br/>
>reader PbjReceiver ReceiveQueue=PyToJava <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Save a nice table. }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ SemanticTableFileWriter SubDirectory=table <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Save HTML. }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ pretty.html.HtmlTextWriter SubDirectory=html <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Save marked text. }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ pretty.plaintext.PrettyTextWriterFit SubDirectory=text <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Perform steps to stop the pbj pipeline }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [PbjStopper](https://github.com/apache/ctakes/wiki/PbjStopper) <br/>
