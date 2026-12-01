# Scientific Validation

## Two distinct evaluation objectives

| Objective | Evidence status |
| --- | --- |
| Animal body segmentation | Evaluation on a reserved annotated test subset is documented |
| Behavioral freezing classification | Formal comparison against qualified human annotations remains pending |

Segmentation IoU measures mask overlap against reference annotations. It does not measure behavioral classification sensitivity, specificity, episode agreement or session-level freezing error.

The available records do not establish that all annotated samples represent independent animals or that splitting was performed exclusively by animal. Independence and group-aware evaluation require verification of sample provenance.

## Further evaluation requirements

A behavioral validation protocol should define reference annotations, assess agreement between automated and human episode detection, quantify session-level discrepancies and evaluate tracking coverage. Evaluation across animals, recording conditions and protocols should account for dependence between observations.

No numerical results, independent replication or generalization claims are presented in this public documentation.


[Back to project overview](../README.md)
