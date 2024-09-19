# ctakes-pbj
> 

A Python Bridge to Java (PBJ). 
<details>
<summary>Problem Statement</summary>
Solutions start with identifying the problem. 
Our problem is the lack of a standardized path to move information from cTAKES to a python program (and back again).
Having that ability is very important as most modern Machine Learning is done in Python.
</details>

<details>
<summary>Solution</summary>
The information that we want to move is stored in an object called a CAS (Common Analysis System). 
All objects within the CAS are of a Type defined in an extensible Type System. 
For instance a discovered instance of "cancer" is stored in the CAS as an object of Type "DiseaseOrderMention".  

The next step was for us to choose a method of delivery for our path of information.
We were looking for something that could handle multiple sub-pipelines, allow for parallel sub-pipelines, 
and a method that is fast, reusable, and easy to use.  

[Apache ActiveMQ](https://activemq.apache.org/components/artemis/) Message Broker combined with
[dkpro-cassis](https://github.com/dkpro/dkpro-cassis) became apparent as the ideal solution to our problem, 
allowing what we hoped for above and more.
</details>

<details>
<summary>How it Works</summary>

![](images/step_1.png)

![](images/step_2.png)

![](images/step_3.png)

![](images/step_4.png)
</details>

<details>
<summary>Other Configurations</summary>

![](images/other_configs.png)
</details>

> 
[Piper Files](#Piper-Files)


---
## Piper Files

### Pbj Starter
<details>
<summary>  This is a piper file that will perform initial steps required for running a ctakes-pbj pipeline.</summary>

[Pbj Starter](https://github.com/apache/ctakes/blob/main/ctakes-pbj/src/user/resources/org/apache/ctakes/pbj/pipeline/PbjStarter.piper)  

> $\textcolor{gray}{\textsf{//  This is a piper file that will perform initial steps required for running a ctakes-pbj pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// Add "load PbjStarter" to the beginning of your piper file. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{//  This piper will start the Apache Artemis broker pointed to by the -a parameter on the command line. }}$<br>
> $\textcolor{gray}{\textsf{//  It will pause for 5 seconds to allow artemis to fully launch. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{//  This piper will then pip the python package requirements for ctakes-pbj }}$<br>
> $\textcolor{gray}{\textsf{//  in an environment pointed to by the -v parameter on the command line. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{//  To skip the step of runnning a pip of ctakes-pbj, set --pipPbj to "no" }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Set the command line parameter -a to accept the directory of the Artemis broker. }}$<br>
> $\textcolor{brown}{\textsf{cli}}$ $\textcolor{purple}{\textsf{ArtemisBroker}}$= $\textcolor{violet}{\textsf{a}}$<br>
> $\textcolor{gray}{\textsf{// Set the command line parameter -v to accept the directory of the Python environment. }}$<br>
> $\textcolor{brown}{\textsf{cli}}$ $\textcolor{purple}{\textsf{VirtualEnv}}$= $\textcolor{violet}{\textsf{v}}$<br>
> $\textcolor{gray}{\textsf{// Set the command line parameter --pipPbj to 'no' to avoid a pip of pbj at the beginning of the run. }}$<br>
> $\textcolor{brown}{\textsf{cli}}$ $\textcolor{purple}{\textsf{PipPbj}}$= $\textcolor{violet}{\textsf{pipPbj}}$<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// Write nice big banners when ctakes starts and finishes. }}$<br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{WriteBanner}}$= $\textcolor{violet}{\textsf{yes}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// Start the Artemis broker and pause 5 seconds. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// Important: You must create an Artemis Broker before running. }}$<br>
> $\textcolor{gray}{\textsf{// See "Creating a Broker Instance" at (http)s://activemq.apache.org/components/artemis/documentation/1.0.0/running-server.html }}$<br>
> $\textcolor{gray}{\textsf{// The ArtemisBroker must point to the directory of the broker that you create. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{ArtemisStarter}}$ $\textcolor{purple}{\textsf{Pause}}$= $\textcolor{violet}{\textsf{5}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// pip the dependency packages in case your environment doesn't have them or needs an update. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{PbjPipper}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add the Finished Logger for some run statistics. }}$<br>
> $\textcolor{green}{\textsf{addLast}}$ $\textcolor{blue}{\textsf{util.log.FinishedLogger}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Force a stop, just in case some external process is trying to stay connected. }}$<br>
> $\textcolor{gray}{\textsf{// To disable the forced exit, use "set ForceExit=no" }}$<br>
> $\textcolor{green}{\textsf{addLast}}$ [ExitForcer](ctakes-core#ExitForcer) $\textcolor{purple}{\textsf{Pause}}$= $\textcolor{violet}{\textsf{3}}$<br>
</details>


### Pbj Stopper
<details>
<summary>  This is a piper file that will perform final steps required for stopping a ctakes-pbj pipeline.</summary>

[Pbj Stopper](https://github.com/apache/ctakes/blob/main/ctakes-pbj/src/user/resources/org/apache/ctakes/pbj/pipeline/PbjStopper.piper)  

> $\textcolor{gray}{\textsf{//  This is a piper file that will perform final steps required for stopping a ctakes-pbj pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// Add "load PbjStopper" to the end of your piper file. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{//  This piper will stop the Apache Artemis broker pointed to by the -a parameter on the command line. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Set the command line parameter -a to accept the directory of the Artemis installation. }}$<br>
> $\textcolor{brown}{\textsf{cli}}$ $\textcolor{purple}{\textsf{ArtemisBroker}}$= $\textcolor{violet}{\textsf{a}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Stop the Artemis Broker }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{ArtemisStopper}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add the Finished Logger for some run statistics. }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{util.log.FinishedLogger}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Force a stop, just in case some external process is trying to stay connected. }}$<br>
> $\textcolor{gray}{\textsf{// To disable the forced exit, use "set ForceExit=no" }}$<br>
> $\textcolor{green}{\textsf{addLast}}$ [ExitForcer](ctakes-core#ExitForcer) $\textcolor{purple}{\textsf{Pause}}$= $\textcolor{violet}{\textsf{3}}$<br>
</details>


