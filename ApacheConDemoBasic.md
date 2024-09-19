> <br/>
>$\textcolor{gray}{\textsf{// Run using command line parameters }}$
> <br/>
>$\textcolor{gray}{\textsf{// -p ApacheConDemoBasic }}$
> <br/>
>$\textcolor{gray}{\textsf{// -i org/apache/ctakes/examples/notes/apache_con/Patient123 }}$
> <br/>
>$\textcolor{gray}{\textsf{// -o {your output directory} }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Use our simple extension of AbstractFileTreeReader. }}$
> <br/>
>reader ApacheConDemoReader <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Add our simple regex engine to the pipeline. }}$
> <br/>
>$\textcolor{gray}{\textsf{// By default finds biopsy. }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ ApacheConDemoEngine <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Add our simple regex engine to the pipeline. }}$
> <br/>
>$\textcolor{gray}{\textsf{// Find Imaging mentions. }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ ApacheConDemoEngine REGEX_CUI=AC456 REGEX=diagnostic imaging|MRI <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Use our simple extension of AbstractJCasFileWriter. }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ ApacheConDemoWriter <br/>
> <br/>
>$\textcolor{green}{\textsf{add}}$ FileTreeXmiWriter SubDirectory=XMI <br/>
