# Utilities

| Name | Description |
|---|---|
|[Annotation Remover](ctakes-core#Annotation-Remover)|Removes annotations of a given type from the JCas.|
|[CommandRunner](ctakes-core#CommandRunner)|Runs an external process.|
|[CtakesRunner](ctakes-core#CtakesRunner)|Starts a new instance of cTAKES with the given piper parameters.|
|[Deprecated Finished Logger](ctakes-core#Deprecated-Finished-Logger)|use FinishedLogger in (sub) package log.|
|[Document ID Printer](ctakes-core#Document-ID-Printer)|Logs the Document ID to Log4j and Standard Output.|
|[ExitForcer](ctakes-core#ExitForcer)|Forcibly Exits cTAKES.  Use only at the end of a pipeline.|
|[Finished Logger](ctakes-core#Finished-Logger)|Writes a banner message COMPLETE to the log when all processing is finished.|
|[JCas Copy Annotator](ctakes-core#JCas-Copy-Annotator)|Copies document text and all annotations into a new JCas.|
|[Knowtator XML Reader (SHARP)](ctakes-core#Knowtator-XML-Reader-(SHARP))|Reads annotations from SHARP schema Knowtator XML files in a directory.|
|[MrsDrSentenceJoiner](ctakes-core#MrsDrSentenceJoiner)|Joins Sentences with person titles Mr. Mrs. Dr. that have been split by SentenceDetectorBIO.|
|[Null Annotator](ctakes-core#Null-Annotator)|Does absolutely nothing.|
|[Overlap Annotator](ctakes-core#Overlap-Annotator)|Removes or modifies annotations that overlap.|
|[PatientNoteCollector](ctakes-core#PatientNoteCollector)|Caches each Document JCas in a Patient JCas as a View.|
|[PiperFileRunEngine](ctakes-core#PiperFileRunEngine)|Analysis Engine that executes the PiperFileRunner.  Kludge for desc files (CPE).|
|[PythonPipper](ctakes-core#PythonPipper)|Will pip a specified python package.|
|[PythonRunner](ctakes-core#PythonRunner)|Starts a Python process with the given parameters.|
|[Start or Finish Logger](ctakes-core#Start-or-Finish-Logger)|Simple Annotator to place before and after other annotators that do not Log their Start and Finish.|
