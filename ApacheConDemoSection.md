>$\textcolor{gray}{\textsf{// Annotate sections by known regex }}$
> <br/>
>$\textcolor{gray}{\textsf{//add BsvRegexSectionizer }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ SimpleSegmentAnnotator <br/>
> <br/>
>$\textcolor{gray}{\textsf{//add ParagraphAnnotator }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//add SentenceDetector }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ SentenceDetectorAnnotatorBIO classifierJarPath=/org/apache/ctakes/core/models/sentdetect/model.jar <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Save simple information }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ ApacheConSentenceWriter <br/>
