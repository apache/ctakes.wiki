# DefaultJCasTermAnnotator.java

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| LookupXml  | Path to the xml file containing information for dictionary lookup configuration. |  |org/apache/ctakes/dictionary/lookup/fast/sno_rx_16ab.xml  | false |
| DictionaryDescriptor | Path to Dictionary spec xml |  | org/apache/ctakes/dictionary/lookup/fast/sno_rx_16ab.xml  | false |
| windowAnnotations | Type of Lookup window to use |  | org.apache.ctakes.typesystem.type.textspan.Sentence | false |
| exclusionTags | Set of exclusion POS tags |  | VB,VBD,VBG,VBN,VBP,VBZ,CC,CD,DT,EX,IN,LS,MD,PDT,POS,PP,PP$,PRP,PRP$,RP,TO,WDT,WP,WPS,WRB | false |
| windowAnnotations | Minimum number of characters for a term |  |  | false |

# OverlapJCasTermAnnotator

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| consecutiveSkips | Number of consecutive non-comma tokens that can be skipped |  |  | false |
| totalTokenSkips | Number of total tokens that can be skipped |  |  | false |
| LookupXml  | Path to the xml file containing information for dictionary lookup configuration. |  |org/apache/ctakes/dictionary/lookup/fast/sno_rx_16ab.xml  | false |
| DictionaryDescriptor | Path to Dictionary spec xml |  | org/apache/ctakes/dictionary/lookup/fast/sno_rx_16ab.xml  | false |
| windowAnnotations | Type of Lookup window to use |  | org.apache.ctakes.typesystem.type.textspan.Sentence | false |
| exclusionTags | Set of exclusion POS tags |  | VB,VBD,VBG,VBN,VBP,VBZ,CC,CD,DT,EX,IN,LS,MD,PDT,POS,PP,PP$,PRP,PRP$,RP,TO,WDT,WP,WPS,WRB | false |
| windowAnnotations | Minimum number of characters for a term |  |  | false |

