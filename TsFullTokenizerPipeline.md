>$\textcolor{gray}{\textsf{// Commands and parameters to create a token processing pipeline with sections, paragraphs and lists }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Annotate sections by known regex }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ BsvRegexSectionizer <br/>
> <br/>
>$\textcolor{gray}{\textsf{// The sentence detector needs our custom model path, otherwise default values are used. }}$
> <br/>
>$\textcolor{gray}{\textsf{//add concurrent.ThreadSafeSentenceDetectorBio classifierJarPath=/org/apache/ctakes/core/models/sentdetect/model.jar }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// The SentenceDetectorAnnotatorBIO is a lumper that works well for notes in which end of line does not indicate a sentence. }}$
> <br/>
>$\textcolor{gray}{\textsf{// If that is not your case, then you may get better results using the more standard SentenceDetector }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ concurrent.ThreadSafeSentenceDetector <br/>
> <br/>
>$\textcolor{gray}{\textsf{// By default, paragraphs are parsed using empty lines as separators and Part //: }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ ParagraphAnnotator <br/>
>$\textcolor{gray}{\textsf{// Fix sentences so that no sentence spans across two or more paragraphs. }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ ParagraphSentenceFixer <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Use regular expressions created for the Pitt notes to discover formatted lists and tables. }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ ListAnnotator <br/>
>$\textcolor{gray}{\textsf{// Fix sentences so that no sentence spans across two or more list entries. }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ ListSentenceFixer <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Now we can finally tokenize, tag parts of speech and chunk using adjusted sentences. }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ TokenizerAnnotatorPTB <br/>
