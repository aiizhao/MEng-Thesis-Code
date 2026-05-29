# `run_wcru.ipynb`
This notebook runs the Leiden and/or WCru community detection algorithms on a dual graph representation of a street network. The notebook accepts an input list of `alpha` parameters to run, which control the importance placed on attribute homogeneity versus structural connectivity. Running with `alpha = 0` is equivalent to running pure Leiden.

## Leiden

We treat Leiden as our structure-only baseline method that does not take node attributes into account. Leiden partitions a graph into communities that are more densely connected internally than with the rest of the network. Applied to the dual road graph, each community represents a cluster of road segments that frequently connect to each other — a natural delivery zone or neighbourhood unit.

We employ the Leiden algorithm with a modularity-based quality function tailored to directed networks. The quality function preserves each node's in-degree and out-degree while randomizing edges. For a directed graph $G = (V, E)$ with adjacency matrix $A$, out-degrees $k_i^{out}$, in-degrees $k_i^{in}$, and total number of directed edges $m = |E|$, the modularity of a partition $\sigma$ is defined as:

$$
Q(\sigma)=\frac{1}{m}\sum_{i,j\in V}\left(A_{ij} - \frac{k_i^{out}k_i^{in}}{m}\right)\delta(\sigma_i, \sigma_j)
$$

where $\sigma_i$ is the community assignment of node $i$, and $\delta(\sigma_i, \sigma_j)$ is 1 if $i$ and $j$ are in the same community and 0 otherwise.

This objective compares the observed density of directed edges within communities to the density expected under a null model in which edges are placed at random but node degrees are preserved, thereby favoring partitions with more internal edges than expected given the degree sequence.



## WCru

We use WCru as our baseline method that incorporates node attributes into community detection while preserving the original graph topology. WCru follows an early-fusion strategy in which nodes are first clustered purely based on semantic similarity, and then edge weights are modified accordingly to reflect similarities between neighboring nodes. Finally, weighted Leiden is applied to produce a final partition.

### Semantic Clustering

In the first phase of the original WCru algorithm, semantic clustering is conducted via SOM: Self-Organizing Map. Each instance $x_i$ is treated as an input pattern to a Kohonen map defined on a two-dimensional grid of $l \times l$ neurons, where $l$ is set equal to the number of attributes used. SOM training yields a mapping from each node $v_i$ to a best-matching neuron, grouping nodes with similar semantic profiles into the same or nearby neurons. The outcome of this phase is a semantic partition $C_{SOM}$ of all nodes in $G_{dual}$.

Because the original WCru algorithm was designed to handle only binary feature vectors, we adapt the first phase to accept mixed attributes — both numerical and categorical — by using a modified Gower-SOM algorithm. Instead of Euclidean distance, Gower-SOM uses Gower distance to measure the similarity between two sets of node attributes.

Gower distance is designed for data with mixed feature types — continuous, ordinal, and categorical — in the same vector. For two instances

$$
x_i = (x_i^0,\dots,x_i^{l-1}), \quad x_j = (x_j^0,\dots,x_j^{l-1})
$$

with $l$ attributes, Gower defines a per-attribute similarity score $s_{ij}^k \in [0,1]$ and an indicator $\delta_{ij}^k$ that is 1 if attribute $k$ is comparable between $i$ and $j$, and 0 otherwise.

The Gower similarity is:

$$
S_{Gower}(x_i, x_j)=\frac{\sum_{k=1}^{l} s_{ij}^k \delta_{ij}^k}{\sum_{k=1}^{l} \delta_{ij}^k}
$$

and the Gower distance is:

$$
D_{Gower}(x_i, x_j)=1-S_{Gower}(x_i, x_j)
$$

The definition of $s_{ij}^k$ depends on the attribute type:

- Numeric: $s_{ij}^k = 1 - \frac{|x_i^k - x_j^k|}{R_k}$ where $R_k$ is the range of attribute $k$ over the dataset.
- Categorical: $s_{ij}^k$ = $1$ if $x_i^k = x_j^k$ and $0$ otherwise

Gower distance thus provides a single bounded dissimilarity measure in $[0,1]$.

### Weight Modification

In the second phase, WCru uses $C_{SOM}$ to reweight the edges of the original graph $G_{dual}$ and then performs standard community detection on the resulting weighted graph.

For each pair of adjacent vertices $v_i, v_j$, the weight of the edge $e(v_i, v_j)$ is modified according to their assignments in $C_{SOM}$. Let $d_{ij}$ denote the Gower distance between the neurons to which $v_i$ and $v_j$ are mapped in the SOM lattice, scaled to $[0,1]$, and let:

$$
\delta_{ij} =
\begin{cases}
1, & v_i \text{ and } v_j \text{ belong to the same semantic cluster} \\
0, & \text{otherwise}
\end{cases}
$$

The new edge weight is defined as:

$$
w_{ij} = 1 + \alpha(1 - d_{ij})\delta_{ij}
$$

where $\alpha \geq 1$ is the hyperparameter controlling the strength of semantic influence. Thus, edges connecting nodes with similar attributes are likely to receive higher weights, while edges between semantically dissimilar nodes keep the baseline weight of 1. 

After reweighting $G_{dual}$, WCru runs weighted Louvain using modularity $Q$ as the quality function, where:

$$
Q(\sigma)=\frac{1}{m}\sum_{i,j\in V}\left(w_{ij} - \frac{k_i^{out}k_i^{in}}{m}\right)\delta(\sigma_i, \sigma_j)
$$

to produce a final partition of the dual graph nodes into communities.