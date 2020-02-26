Changes in the configuration from the coarsening PR:

| Attribute Name | Attribute Type | Valid value range | Comment | Depends on | Default Value |
|----------------|----------------|-------------------|---------|------------|---------------|
| thresholdType | String | "relative", "absolute" | Whether the thresholds for coarsening and refinement are relative or absolute values. Only used in the classification coarsening functor. | coarseningFunctorType="classification" | "absolute" |
|refinementThreshold **(replaces threshold)** | Float | [0.0, inf) | Threshold for refinement. Only grid points with scores above this threshold are considered for refinement. | | 0.0 |
|coarseningThreshold | Float | [0.0, inf) | Threshold for coarsening. Only grid points with scores below this threshold are considered for refinement. |thresholdType | 0.0 |
| numRefinementPoints **(replaces noPoints)** | Integer | [0, inf) | The maximal number of points to refine during one refinement. Only has an effect for classification. | coarseningFunctorType="classification" | 5|
| numCoarseningPoints | Integer | [0, inf) | The maximal number of points to coarsen during one coarsening. Only has an effect for classification. | coarseningFunctorType="classification" | 5|
| coarsenInitialPoints | Boolean | true, false | Whether to coarsen points that are part of the initial decomposition. Setting this to true can cause problems with some decomposition types. | | false|
| coarseningFunctorType | String | "surplus", "surplusVolume", "classification" | The functor type used for coarsening. For classification settings, "classification" is the best choice. | | surplus|
