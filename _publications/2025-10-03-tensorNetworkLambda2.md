---
title: "Congestion bounds via Laplacian eigenvalues and their application to tensor networks with arbitrary geometry"
collection: publications
permalink: /publication/tensorNetworkLambda2
excerpt: 'We use eigenvalues of the graph laplacian to prove bounds on vertex congestion.'
date: 2025-10-03
venue: 'arXiv Preprint'
paperurl: 'https://arxiv.org/abs/2510.02725'
citation: 'Mukherjee, Sayan and Akiyama, Shinichiro. "Congestion bounds via Laplacian eigenvalues and their application to tensor networks with arbitrary geometry." <i>arXiv Preprint arXiv:2510.02725</i>'
---
Embedding the vertices of arbitrary graphs into trees while minimizing some measure of overlap is an important problem with applications in computer science and physics.
In this work, we consider the problem of bijectively embedding the vertices of an  $n$-vertex graph  $G$ into the leaves of an $n$-leaf rooted binary tree $\mathcal{B}$ .
The congestion of such an embedding is given by the largest size of the cut induced by the two components obtained by deleting any vertex of $\mathcal{B}$.
The congestion $\mathrm{cng}(G)$ is defined as the minimum congestion obtained by any embedding.
We show that $\lambda_2(G)\cdot 2n/9 \le \mathrm{cng}(G)\le \lambda_n(G)\cdot 2n/9$, where $0=\lambda_1(G)\le\cdots\le\lambda_n(G)$ are the Laplacian eigenvalues of $G$.
We also provide a contraction heuristic given by hierarchically spectral clustering the original graph, which we numerically find to be effective in finding low congestion embeddings for sparse graphs.
We numerically compare our congestion bounds on different families of graphs with regular structure (hypercubes and lattices), random graphs, and tensor network representations of quantum circuits.
Our results imply lower and upper bounds on the memory complexity of tensor network contraction in terms of the underlying graph. 

[Download paper here](https://arxiv.org/pdf/2510.02725)

