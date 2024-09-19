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
>$\textcolor{gray}{\textsf{//  This piper will then launch a python PBJ pipeline that runs the negation model from the external project }}$
> <br/>
>$\textcolor{gray}{\textsf{//  Clinical NLP Transformers (cnlp_transformers), which can be found at }}$
> <br/>
>$\textcolor{gray}{\textsf{//  https://github.com/Machine-Learning-for-Medical-Language/cnlp_transformers }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  To run this pipeline from the command line, use the parameters: }}$
> <br/>
>$\textcolor{gray}{\textsf{//  -p CnlptNegation }}$
> <br/>
>$\textcolor{gray}{\textsf{//  -v {python environment Directory} }}$
> <br/>
>$\textcolor{gray}{\textsf{//  -a {Artemis Broker Directory} }}$
> <br/>
>$\textcolor{gray}{\textsf{//  -i {Input Document Directory} }}$
> <br/>
>$\textcolor{gray}{\textsf{//  -o {Output Directory} }}$
> <br/>
>$\textcolor{gray}{\textsf{//  --key {UMLS Key} }}$
> <br/>
>$\textcolor{gray}{\textsf{//  A standard command-line option is the specification of whether or not to pip the ctakes-pbj package. }}$
> <br/>
>$\textcolor{gray}{\textsf{//  By default ctakes-pbj will be pip ed at the beginning of a run.  You can turn this off with: }}$
> <br/>
>$\textcolor{gray}{\textsf{//  --pipPbj no }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Sets up required parameters, starts your Artemis Brokerh, pips the PBJ project. }}$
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
>$\textcolor{gray}{\textsf{// pip the cnlp_transformers project and its dependencies. }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ PythonRunner Command=-m pip install resources/org/apache/ctakes/examples/ctakes_cnlpt_py/ Wait=yes <br/>
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// There is a fixed order to queue specification in python pipelines. }}$
> <br/>
>$\textcolor{gray}{\textsf{// The incoming (receiver) queue is named first, the outgoing (sender) queue is named second. }}$
> <br/>
>$\textcolor{gray}{\textsf{// TODO: Right now cnlpt isnt using --output_dir.  Need to figure out why. }}$
> <br/>
>$\textcolor{gray}{\textsf{// add PythonRunner Command=-m ctakes_cnlpt.negation_pipeline JavaToPy PyToJava --output_dir $OutputDirectory LogFile=negation_pipeline.log }}$
> <br/>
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
>$\textcolor{orange}{\textsf{load}}$ [DictionarySubPipe](https://github.com/apache/ctakes/wiki/DictionarySubPipe) <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Send CAS to Artemis at the specified queue.  Send stop signal when processing has finished. }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ PbjJmsSender SendQueue=JavaToPy SendStop=yes <br/>
