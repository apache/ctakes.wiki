# Annotation Engines

| Name | Description |
|---|---|
|[CCDA Sectionizer](ctakes-core#CCDA-Sectionizer)|Annotates Document Sections by detecting Section Headers using Regular Expressions provided in a File.|
|[End of Line Sentence Splitter](ctakes-core#End-of-Line-Sentence-Splitter)|Re-annotates Sentences based upon short lines, preventing a Sentence from spanning over an intentional line break.|
|[LabValueFinder](ctakes-core#LabValueFinder)|Associates Lab Mentions with values.|
|[List Annotator](ctakes-core#List-Annotator)|Annotates formatted List Sections by detecting them using Regular Expressions provided in an input File.|
|[List Entry Negator](ctakes-core#List-Entry-Negator)|Checks List Entries for negation, which may be exhibited differently from unstructured negation.|
|[List Paragraph Fixer](ctakes-core#List-Paragraph-Fixer)|Re-annotates Paragraphs based upon existing Lists, preventing a Paragraph from spanning more than one List.|
|[List Sentence Splitter](ctakes-core#List-Sentence-Splitter)|Re-annotates Sentences based upon existing List Entries, preventing a Sentence from spanning more than one List Entry.|
|[Paragraph Annotator](ctakes-core#Paragraph-Annotator)|Annotates Paragraphs by detecting them using Regular Expressions provided in an input File or by empty text lines.|
|[Paragraph Sentence Splitter](ctakes-core#Paragraph-Sentence-Splitter)|Re-annotates Sentences based upon existing Paragraphs, preventing a Sentence from spanning more than one Paragraph.|
|[Prose Sentence Detector](ctakes-core#Prose-Sentence-Detector)|Sentence detector that uses B I O for determination.  Useful for documents in which newlines may not indicate sentence boundaries.|
|[PTB Tokenizer](ctakes-core#PTB-Tokenizer)|Annotates Document Penn TreeBank Tokens.|
|[Regex Sectionizer](ctakes-core#Regex-Sectionizer)|Annotates Document Sections by detecting Section Headers using Regular Expressions provided in a Bar-Separated-Value (BSV) File.|
|[Sectionizer](ctakes-core#Sectionizer)|Annotates Document Sections by detecting Section Headers in template.|
|[Sentence Detector](ctakes-core#Sentence-Detector)|Annotates Sentences based upon an OpenNLP model.|
|[Single Sectionizer](ctakes-core#Single-Sectionizer)|Annotates Document as a single Section.|
|[Tag Sectionizer](ctakes-core#Tag-Sectionizer)|Annotates Document Sections by detecting start and end Section Tags.|
|[Thread Safe Sentence Detector](ctakes-core#Thread-Safe-Sentence-Detector)|Annotates Sentences based upon an OpenNLP model.|
|[Thread Safe Sentence Detector BIO](ctakes-core#Thread-Safe-Sentence-Detector-BIO)|Thread safe sentence detector that uses B I O for determination.  Useful for documents in which newlines may not indicate sentence boundaries.|
|[Tokenizer](ctakes-core#Tokenizer)|Annotates Document Tokens.|
