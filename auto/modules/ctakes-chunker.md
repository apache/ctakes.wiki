# ctakes-chunker
> 

In cTAKES when we refer to a "chunker" we often mean a shallow parser, i.e. a component that tags noun phrases, verb phrases, etc.  
This project provides a [Apache UIMA](https://uima.apache.org/) wrapper around the popular [Apache OpenNLP](https://opennlp.apache.org/) chunker. 

> 
[Piper Files](#Piper-Files)


---
## Piper Files

### Chunker Sub Pipe
<details>
<summary> Commands and parameters to create a default chunker processing sub-pipeline.</summary>

[Chunker Sub Pipe](https://github.com/apache/ctakes/blob/main/ctakes-chunker/src/user/resources/org/apache/ctakes/chunker/pipeline/ChunkerSubPipe.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a default chunker processing sub-pipeline. }}$<br>
> $\textcolor{gray}{\textsf{//  This is not a full pipeline. }}$<br>
> <br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{Chunker}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{adjuster.ChunkAdjuster}}$ NP,NP 1<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{adjuster.ChunkAdjuster}}$ NP,PP,NP 2<br>
</details>


### Ts Chunker Sub Pipe
<details>
<summary> Commands and parameters to create a thread-safe default chunker processing sub-pipeline.</summary>

[Ts Chunker Sub Pipe](https://github.com/apache/ctakes/blob/main/ctakes-chunker/src/user/resources/org/apache/ctakes/chunker/pipeline/TsChunkerSubPipe.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a thread-safe default chunker processing sub-pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// This is not a full pipeline. }}$<br>
> <br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeChunker}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{adjuster.ChunkAdjuster}}$ NP,NP 1<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{adjuster.ChunkAdjuster}}$ NP,PP,NP 2<br>
</details>


