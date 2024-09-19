
# LvgAnnotator 

**Adds cononical form of words.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| PostLemmas | Whether to extract the lexical variants and write to cas (creates large files |  | false | false |
| UseLemmaCache | Whether to use a cache for lemmas |  | false | false |
| LemmaCacheFileLocation | Path to lemma cache file -- if useLemmaCache and postLemmas are true |  | org/apache/ctakes/lvg/2005_lemma.voc | false |
| LemmaCacheFrequencyCutoff | Threshold for the frequency of a lemma to be loaded into the cache |  | 20 | false |
| UseSegments | Whether to use segments found in upstream cTAKES components |  | false | false |
| SegmentsToSkip | Segment IDs to skip during processing |  | {} | false |
| XeroxTreebankMap | Mapping from Xerox parts of speech to Treebank equivalents |  |  | false |
| UseCmdCache | Use cache to track canonical forms |  | false | false |
| CmdCacheFileLocation | File with stored cache of canonical forms |  | org/apache/ctakes/lvg/2005_norm.voc | false |
| CmdCacheFrequencyCutoff | Minimum frequency required for loading from cache |  | 20 | false |
| ExclusionSet | Words to exclude when doing LVG normalization |  |  | false |

