>$\textcolor{gray}{\textsf{// Read XMI File using -i from the command line to specify input file }}$
> <br/>
>reader XmiTreeReader <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Write html }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ html.HtmlTextWriter SubDirectory=HTML <br/>
> <br/>
>$\textcolor{gray}{\textsf{// write -marked- plaintext }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ pretty.plaintext.PrettyTextWriterFit SubDirectory=TEXT <br/>
> <br/>
>$\textcolor{gray}{\textsf{// write property list }}$
> <br/>
>$\textcolor{gray}{\textsf{//add property.plaintext.PropertyTextWriterFit }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Writes a list of Semantic information about discovered annotations to files. }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ SemanticTableFileWriter SubDirectory=TUI <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Announce completion }}$
> <br/>
>$\textcolor{green}{\textsf{addLast}}$ util.log.FinishedLogger <br/>
