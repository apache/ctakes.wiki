
# BackwardsTimeAnnotator 

**Annotates absolute time / date Temporal expressions.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| TimexView | View to write timexes to (used for ensemble methods) |  |  | false 
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |

# ConsecutiveSentencesEventEventRelationAnnotator 

**Creates Event - Event TLinks between consecutive sentences.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| ProbabilityOfKeepingANegativeExample | probability that a negative example should be retained for training |  |  | false |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |

# ConsecutiveSentencesEventTimeRelationAnnotator 

**Creates Event - Time TLinks between consecutive sentences.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| ProbabilityOfKeepingANegativeExample | probability that a negative example should be retained for training |  |  | false |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |

# ConstituencyBasedTimeAnnotator 

**Creates Timex annotations.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| TimexView | View to write timexes to (used for ensemble methods |  |  | false |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |


# ContextualModalityAnnotator 

**Sets Modality based upon context.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |


# CRFTimeAnnotator 

**Annotates absolute time / date Temporal expressions into a View.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| TimexView | View to write timexes to (used for ensemble methods |  |  | false |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |

# DeepPheAnaforaXMLReader 

**Reads annotations from DeepPhe schema Anafora XML files in a directory.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| anaforaDirectory | root directory of the Anafora-annotated files |  |  | true |
| anaforaSuffixes | list of suffixes that might be added to a file name to identify the Anafora XML annotations file; only the first suffix corresponding to a file will be used |  |  | false |

# DocTimeRelAnnotator 

**Annotates event relativity to document creation time.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| ProbView |  |  |  | false |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |


# DocTimeRelBertRestAnnotator 

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| ParamRestHost | Host where the REST server can be found |  |  | false |
| ParamRestPort | Port to use to reach BERT REST server |  |  | false |


# EventAdmissionTimeAnnotator 

**Adds Temporal Relations for Events with respect to the time of Patient Admission.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |


# EventAnnotator 

**Annotates Temporal Events.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| ProbabilityOfKeepingANegativeExample | probability that a negative example should be retained for training |  |  | false |
| WhetherToDoFeatureSelection | the Chi-squared threshold at which features should be removed |  |  | false |
| NumOfNeighborForSMOTE | the number of neighbors used for minority instances for SMOTE algorithm |  |  | false |
| FeatureSelectionURI | provides a URI where the feature selection data will be written |  |  | false |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |


# EventDischargeTimeAnnotator 

**Adds Temporal Relations for Events with respect to the time of Patient Discharge.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |


# EventEventCNNAnnotator 

**Creates Event - Event TLinks with Convolutional Neural Network.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |


# EventEventCRFRelationAnnotator 

**Creates Event - Event TLinks with Conditional Random Field.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| TimexView | View to write timexes to (used for ensemble methods |  |  | false |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |


# EventEventI2B2RelationAnnotator 

**Creates Event - Event TLinks with I2B2 model.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| ProbabilityOfKeepingANegativeExample | probability that a negative example should be retained for training | | | false |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |


# EventEventRelationAnnotator 

**Creates Event - Event TLinks.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |

# EventEventRelationGoldContainerAnnotator 

**Creates Event - Event TLinks from the Gold View.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| ProbabilityOfKeepingANegativeExample | probability that a negative example should be retained for training | | | false |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |

# EventEventRelationSeedBasedAnnotator 

**Creates Event - Event TLinks from Seeds.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| ProbabilityOfKeepingANegativeExample | probability that a negative example should be retained for training | | | false |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |


# EventTimeCNNAnnotator 

**Creates Event - Time TLinks with Convolutional Neural Network.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |


# EventTimeI2B2RelationAnnotator 

**Creates Event - Time TLinks with I2B2 model.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| ProbabilityOfKeepingANegativeExample | probability that a negative example should be retained for training | | | false |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |


# EventTimeRelationAnnotator 

**Creates Event - Time TLinks.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| ProbabilityOfKeepingANegativeExample | probability that a negative example should be retained for training | | | false |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |


# EventTimeSelfRelationAnnotator 

**Creates Event - Time TLinks.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |

# I2B2TemporalXMLReader 

**Reads annotations from THYME schema I2B2 XML files in a directory.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| PARAM_INPUT_DIR | Directory containing i2b2 files to read |  |  | true |
| PARAM_MAP_THYME | Whether to map i2b2 relations/properties/types to THYME types |  |  | false |


# MetaTimeAnnotator 

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |


# NEPredicateEventAnnotator 

**Creates Events from Identified Annotations and Predicates.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |

# NeuralEventTimeSelfRelationAnnotator 

**Use Neural Network to link temporal events and times. Read the named entity regex - concept id map from the db.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |


# SimpleMedDatesFinder 

**Finds start and stop dates for medication events.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| LookupWindow | Type of Lookup window to use.  Default is Paragraph. |  | DEFAULT_LOOKUP_WINDOW | false |
| SectionList | Path to a file containing a list of sections of interest.  If none is specified then all sections are viable. |  |  | false |
| CuiList | path to a file containing a list of cuis of interest.  If none is specified then all cuis are viable. |  |  | false |

# TemporalBertRestAnnotator 

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| ParamRestHost | Host where the REST server can be found |  |  | false |
| ParamRestPort | Port to use to reach BERT REST server |  |  | false |

# THYMEAnaforaXMLReader 

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| anaforaDirectory | root directory of the Anafora-annotated files |  |  | true |
| anaforaSuffixes | list of suffixes that might be added to a file name to identify the Anafora XML annotations file; only the first suffix corresponding to a file will be used |  |  | false |

# THYMEKnowtatorXMLReader 

**Reads annotations from THYME schema Knowtator XML files in a directory.**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| knowtatorXMLDirectory |  |  |  | true |
| TextDirectory | directory containing the text files (if DocumentIDs are just filenames) defaults to assuming that DocumentIDs are full file paths |  |  | false |
| SetDefaults | whether or not to set default attribute values if no annotation is present |  |  | true |

# ThymePatientViewAnnotator 

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| TextDirectory | directory containing the text files (if DocumentIDs are just filenames) defaults to assuming that DocumentIDs are full file paths |  |  | false |
| SetDefaults | whether or not to set default attribute values if no annotation is present |  |  | true |


# THYMEQAAnaforaXMLReader 

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| anaforaDirectory | root directory of the Anafora-annotated files |  |  | true |
| anaforaSuffixes | list of suffixes that might be added to a file name to identify the Anafora XML annotations file; only the first suffix corresponding to a file will be used |  |  | false |


# THYMETreebankReader 

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| treebankDirectory |  |  |  | true |


# TimeAnnotator 

**...**

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| WhetherToDoFeatureSelection | the Chi-squared threshold at which features should be removed |  |  | false |
| FeatureSelectionURI | provides a URI where the feature selection data will be written |  |  | false |
| NumOfNeighborForSMOTE | the number of neighbors used for minority instances for SMOTE algorithm |  |  | false |
| TimexView | View to write timexes to (used for ensemble methods |  |  | false |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |


# TimexAdmissionTimeAnnotator 

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |

# TimexDischargeTimeAnnotator 

| Parameter name | Parameter description | Example Values | Default | Mandatory |
| --- | --- | --- | --- | --- |
| classifierFactoryClassName | provides the full name of the ClassifierFactory class to be used. |  | {"org.cleartk.ml.jar.JarClassifierFactory"} | false |
| dataWriterFactoryClassName | provides the full name of the DataWriterFactory class to be used. |  | {"org.cleartk.ml.jar.DefaultDataWriterFactory"} | false |
| isTraining | determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set. |  |  | false |
