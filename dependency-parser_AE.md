# ClearNLPDependencyParserAE 

**Analyses Sentence Structure**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| ParserModelFileName | This parameter provides the file name of the dependency parser model required                 by the factory method provided by ClearNLPUtil.  If not specified |  | DependencySharedModel.DEFAULT_MODEL_FILE_NAME | true |
| LemmatizerDataFile | This parameter provides the data file required for the MorphEnAnalyzer. If not                 specified |  | LemmatizerSharedModel.ENG_LEMMATIZER_DATA_FILE | true |
| UseLemmatizer | If true |  | true | true |
| MaxTokens | The maximum length sentence to parse. Longer sentences will have a basic dependency structure created where every node's head is the sentence node. |  |  | false |

