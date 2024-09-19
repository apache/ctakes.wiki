
# ConstituencyParser 

**Adds Terminal Treebank Nodes**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| MODEL_FILENAME | File containing the opennlp-trained parser model |  | org/apache/ctakes/constituency/parser/models/sharpacq-3.1.bin | false |
| MaxTokens | The token limit for sentences we actually parse. Longer sentences will be ignored. |  |  | false |


# ParserEvaluationAnnotator 

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| ParserModel | Parser model file to use for parsing |  | org/apache/ctakes/constituency/parser/models/sharpacqwsj.bin | false |