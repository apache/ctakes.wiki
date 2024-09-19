>$\textcolor{gray}{\textsf{// Commands and parameters to create a default chunker processing sub-pipeline.  This is not a full pipeline. }}$
> <br/>
> <br/>
>$\textcolor{green}{\textsf{add}}$ concurrent.ThreadSafeChunker <br/>
>$\textcolor{green}{\textsf{addDescription}}$ adjuster.ChunkAdjuster NP,NP 1 <br/>
>$\textcolor{green}{\textsf{addDescription}}$ adjuster.ChunkAdjuster NP,PP,NP 2 <br/>
