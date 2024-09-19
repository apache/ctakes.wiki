>$\textcolor{gray}{\textsf{// Commands and parameters to create a default entity attributes processing sub-pipeline.  This is not a full pipeline. }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Add the Dependency parser for use by assertion }}$
> <br/>
>$\textcolor{green}{\textsf{addDescription}}$ ClearNLPDependencyParserAE <br/>
>$\textcolor{gray}{\textsf{// Add the Semantic Role Labeler parser for use by assertion }}$
> <br/>
>$\textcolor{green}{\textsf{add}}$ ClearNLPSemanticRoleLabelerAE <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Add the assertion packages for class lookups }}$
> <br/>
>package org.apache.ctakes.assertion.medfacts <br/>
>package org.apache.ctakes.assertion.attributes <br/>
>$\textcolor{green}{\textsf{add}}$ ConceptConverterAnalysisEngine <br/>
>$\textcolor{green}{\textsf{add}}$ AssertionAnalysisEngineFit <br/>
>$\textcolor{green}{\textsf{add}}$ GenericAttributeAnalysisEngine <br/>
>$\textcolor{green}{\textsf{add}}$ SubjectAttributeAnalysisEngine <br/>
