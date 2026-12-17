---
title: 'GeoGNN: Quantifying and Mitigating Semantic Drift in Text-Attributed Graphs'

authors:
  - admin
  - Jing Ma
  - Jianguo Zhang
  - Zhiwei Liu
  - Jielin Qiu
  - Shirley Kokane
  - Shiyu Wang
  - Haolin Chen
  - Rithesh Murthy
  - Ming Zhu
  - Huan Wang
  - Weiran Yao
  - Caiming Xiong
  - Shelby Heinecke

date: '2026-11-06T00:00:00Z'

publication_types: ['1']

publication: 'Proceedings of the 35th ACM International Conference on Information and Knowledge Management'
publication_short: 'In CIKM 2026'
doi: '10.1145/3799682.3840764'

abstract: |
  Graph neural networks (GNNs) on text-attributed graphs (TAGs) typically encode node texts using pretrained language models (PLMs) and propagate these embeddings through linear neighborhood aggregation. However, the representation spaces of modern PLMs are highly non-linear and geometrically structured, where textual embeddings reside on curved semantic manifolds rather than flat Euclidean spaces. Linear aggregation on such manifolds inevitably distorts geometry and causes semantic drift—a phenomenon where aggregated representations deviate from the intrinsic manifold, losing semantic fidelity and expressive power. To quantitatively investigate this problem, this work introduces a local PCA-based metric that measures the degree of semantic drift and provides the first quantitative framework to analyze how different aggregation mechanisms affect manifold structure. Building upon these insights, we propose Geodesic Aggregation, a manifold-aware mechanism that aggregates neighbor information along geodesics via log–exp mappings on the unit sphere, ensuring that representations remain faithful to the semantic manifold during message passing. We further develop GeoGNN, a practical instantiation that integrates spherical attention with manifold interpolation. Extensive experiments across four benchmark datasets and multiple text encoders show that GeoGNN substantially mitigates semantic drift and consistently outperforms strong baselines, establishing the importance of manifold-aware aggregation in text-attributed graph learning.

tags: ['Graph Neural Networks', 'Text-Attributed Graphs', 'Semantic Drift']
---

The PDF above is the [arXiv v1 preprint](https://arxiv.org/abs/2511.09042v1). Cite and DOI refer to the CIKM 2026 proceedings version.
