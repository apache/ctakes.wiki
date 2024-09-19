>$\textcolor{gray}{\textsf{//  Commands and parameters to create a default dictionary lookup sub-pipeline.  This is not a full pipeline. }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// path to the xml file containing information for dictionary lookup configuration. }}$
> <br/>
>$\textcolor{violet}{\textsf{cli}}$ LookupXml=l <br/>
>$\textcolor{gray}{\textsf{// umls credentials }}$
> <br/>
>$\textcolor{violet}{\textsf{cli}}$ umlsKey=key <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Default fast dictionary lookup }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ concurrent.ThreadSafeFastLookup <br/>
