Welcome to the SCNrank wiki!
Spectral Clustering for Network-based target Ranking' (SCNrank) systematically integrates three types of data: expression profiles from tumor tissue, normal tissue and cell-line PDAC, 
protein-protein interaction network (PPI),
and CRISPR-Cas9 data 
to prioritize potential drug targets for Pancreatic Ductal Adenocarcinoma (PDAC). 

The whole algorithm can be classified into three steps: 
1. using STRING PPI network skeleton, SCNrank constructs tissue integrated networks with tumor and normal tissue PDAC expression profile; 
2. With the same network skeleton, SCNrank constructed cell-line integrated networks using cell-line PDAC expression profile and CRISPR- Cas 9 data. 
3. SCNrank applies a novel spectral clustering approach to reduce data dimension and generate gene clusters that carry common features from both networks. 
Finally, SCNrank applies a scoring scheme called ‘Target Influence score’ (TI), which estimates a given target’s influence towards the cluster it belongs to, for scoring and ranking each drug targets.

For the testing purpose, we uploaded 1.0 version SCNrank.R, which takes graph file as input and generate clusters based on that. We are going to re-write it in python and assemble files in a pipeline. The expected input should be the four types of files mentioned about and the expected output should be a list of ranked targets.