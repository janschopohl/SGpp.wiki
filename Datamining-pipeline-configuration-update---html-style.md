<p>Changes in the configuration from the coarsening PR:</p>
<table>
<tr><th>Attribute Name</th><th>Attribute Type</th><th>Valid value range</th><th>Comment</th><th>Depends on</th><th>Default Value</th></tr>
<tr><td>thresholdType</td><td>String</td><td>"relative", "absolute"</td><td>Whether the thresholds for coarsening and refinement are relative or absolute values. Only used in the classification coarsening functor.</td><td>coarseningFunctorType="classification"</td><td>"absolute"</td></tr>
<tr><td>refinementThreshold <strong>(replaces threshold)</strong></td><td>Float</td><td>[0.0, inf)</td><td>Threshold for refinement. Only grid points with scores above this threshold are considered for refinement.</td><td></td><td>0.0</td></tr>
<tr><td>coarseningThreshold</td><td>Float</td><td>[0.0, inf)</td><td>Threshold for coarsening. Only grid points with scores below this threshold are considered for refinement.</td><td>thresholdType</td><td>0.0</td></tr>
<tr><td>numRefinementPoints <strong>(replaces noPoints)</strong></td><td>Integer</td><td>[0, inf)</td><td>The maximal number of points to refine during one refinement. Only has an effect for classification.</td><td>coarseningFunctorType="classification"</td><td>5</td></tr>
<tr><td>numCoarseningPoints</td><td>Integer</td><td>[0, inf)</td><td>The maximal number of points to coarsen during one coarsening. Only has an effect for classification.</td><td>coarseningFunctorType="classification"</td><td>5</td></tr>
<tr><td>coarsenInitialPoints</td><td>Boolean</td><td>true, false</td><td>Whether to coarsen points that are part of the initial decomposition. Setting this to true can cause problems with some decomposition types.</td><td></td><td>false</td></tr>
<tr><td>coarseningFunctorType</td><td>String</td><td>"surplus", "surplusVolume", "classification"</td><td>The functor type used for coarsening. For classification settings, "classification" is the best choice.</td><td></td><td>surplus</td></tr>
</table>