>$\textcolor{gray}{\textsf{//  This is an example piper file that will spin up a complete pbj pipeline. }}$
> <br/>
>$\textcolor{gray}{\textsf{//  This piper will start the Apache Artemis broker pointed to by the -a parameter on the command line. }}$
> <br/>
>$\textcolor{gray}{\textsf{//  It will pause for 5 seconds to allow Artemis to fully launch. }}$
> <br/>
>$\textcolor{gray}{\textsf{//  This piper will then launch another instance of Apache cTAKES. }}$
> <br/>
>$\textcolor{gray}{\textsf{//  That instance of cTAKES will run the third and final bit of the entire PBJ pipeline. }}$
> <br/>
>$\textcolor{gray}{\textsf{//  This piper will then launch a python PBJ bit of the entire pipeline. }}$
> <br/>
>$\textcolor{violet}{\textsf{set}}$ SetJavaHome=no <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  To run this pipeline from the command line, use the parameters: }}$
> <br/>
>$\textcolor{gray}{\textsf{//  -p SentencePrinter }}$
> <br/>
>$\textcolor{gray}{\textsf{//  -v {python environment Directory} }}$
> <br/>
>$\textcolor{gray}{\textsf{//  -a {Artemis Broker Directory} }}$
> <br/>
>$\textcolor{gray}{\textsf{//  -i {Input Document Directory} }}$
> <br/>
>$\textcolor{gray}{\textsf{//  -o {Output Directory} }}$
> <br/>
>$\textcolor{gray}{\textsf{//  A standard command-line option is the specification of whether or not to pip the ctakes-pbj package. }}$
> <br/>
>$\textcolor{gray}{\textsf{//  By default ctakes-pbj will be pip ed at the beginning of a run.  You can turn this off with: }}$
> <br/>
>$\textcolor{gray}{\textsf{//  --pipPbj no }}$
> <br/>
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Sets up required parameters, starts your Artemis Broker, pips the PBJ project. }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [PbjStarter](https://github.com/apache/ctakes/wiki/PbjStarter) <br/>
> <br/>
>$\textcolor{gray}{\textsf{// }}$
> <br/>
>$\textcolor{gray}{\textsf{// Start another instance of cTAKES, running the pipeline in StartAllExample_end.piper }}$
> <br/>
>$\textcolor{gray}{\textsf{// $OutputDirectory will substitute the value of this cTAKES pipelines value for OutputDirectory. }}$
> <br/>
>$\textcolor{gray}{\textsf{// $ArtemisBroker will substitute the value of this cTAKES pipelines value for ArtemisBroker. }}$
> <br/>
>$\textcolor{gray}{\textsf{// }}$
> <br/>
> <br/>
>$\textcolor{green}{\textsf{add}}$ CtakesRunner Pipeline=-p PbjThirdStep -o $OutputDirectory -a $ArtemisBroker <br/>
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// }}$
> <br/>
>$\textcolor{gray}{\textsf{// Start the python bit of the full pipeline. }}$
> <br/>
>$\textcolor{gray}{\textsf{// }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Declare the python pipeline defining the second step in the total pipeline. }}$
> <br/>
>$\textcolor{violet}{\textsf{set}}$ PbjSecondStep=ctakes_pbj.examples.sentence_printer_pipeline <br/>
> <br/>
>$\textcolor{gray}{\textsf{// There is a fixed order to queue specification in python pipelines. }}$
> <br/>
>$\textcolor{gray}{\textsf{// The incoming (receiver) queue is named first, the outgoing (sender) queue is named second. }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ PythonRunner Command=-m $PbjSecondStep JavaToPy PyToJava LogFile=sentence_printer_pipeline.log <br/>
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// }}$
> <br/>
>$\textcolor{gray}{\textsf{// The pipeline run by this instance of cTAKES. }}$
> <br/>
>$\textcolor{gray}{\textsf{// }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Load a simple token processing pipeline from another pipeline file }}$
> <br/>
>$\textcolor{orange}{\textsf{load}}$ [DefaultTokenizerPipeline](https://github.com/apache/ctakes/wiki/DefaultTokenizerPipeline) <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Send CAS to Artemis at the specified queue.  Send stop signal when processing has finished. }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ PbjJmsSender SendQueue=JavaToPy SendStop=yes <br/>
>$\textcolor{gray}{\textsf{//add PbjStompSender SendQueue=JavaToPy SendStop=yes }}$
> <br/>
