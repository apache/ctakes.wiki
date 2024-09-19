
# ThreadSafeClearNlpDepParser 

**Analyses Sentence Structure**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| UseLemmatizer | If true, use the default ClearNLP lemmatizer, otherwise use lemmas from the BaseToken normalizedToken field | | true | true |
| MaxTokens | The maximum length sentence to parse. Longer sentences will have a basic dependency structure created where every node's head is the sentence node. | | -1 | false |
| DepModel | | | null| false |
| LemmatizerModel |  | | null | false|




# ThreadSafeClearNlpSemRoleLabeler 

**Adds Semantic Roles Relations.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| UseLemmatizer | If true, use the default ClearNLP lemmatizer, otherwise use lemmas from the BaseToken normalizedToken field | | true | true |
| MaxTokens | The maximum length sentence to parse. Longer sentences will have a basic dependency structure created where every node's head is the sentence node. | | -1 | false |
| DepModel | | | null| false |
| LemmatizerModel |  | | null | false|

