---
layout: page
title: Heterogeneous Graph Attention Network 
description:
img: assets/img/proj13_thumb.png
importance: 11
category: data-science
related_publications: false
---

<div class="row">
    <div style="width: 90%; height: 90%;  align: left; max-width:400px; max-height:500px">
 {% include figure.liquid loading="eager" path="assets/img/proj13_thumb.png"
 class="img-fluid rounded z-depth-1" %}
 </div>
</div>

<span style="color:#2698ba; font-size:30px; font-weight:bold;">
Heterogeneous Graph Attention Network 
</span>


In this project, we study [HGAT: Heterogeneous Graph Attention Networks for Semi-supervised Short Text Classification](https://arxiv.org/abs/1903.07293)


[Github repo](https://github.com/BUPT-GAMMA/HGAT)


# HGAT model

Let's start with the data input. Here, we have three feature matrices—one each for documents, topics, and entities—comprising **40 documents**, **12 topics**, and **93 entities**. 

For now, we do not focus on how these initial embeddings are generated, as many models can be used to obtain them.

#### Data Input

- **Documents ($D$):** $40 \times 25$
- **Topics ($T$):** $12 \times 25$
- **Entities ($E$):** $93 \times 16$

Next, we generate all possible pairwise adjacency matrices across the three node types (for a total of $3 \times 3 = 9$ sub-matrices). Even when an underlying relationship is undirected, both directional matrices (such as $40 \times 12$ and $12 \times 40$) are needed so each target node type can aggregate messages from every source node type during matrix multiplication.

#### Adjacency Matrices ($A_{\tau}$)

- **Document–Document ($A_{DD}$):** $40 \times 40$
- **Document–Topic ($A_{DT}$):** $40 \times 12$
- **Document–Entity ($A_{DE}$):** $40 \times 93$
- **Topic–Document ($A_{TD}$):** $12 \times 40$
- **Topic–Topic ($A_{TT}$):** $12 \times 12$
- **Topic–Entity ($A_{TE}$):** $12 \times 93$
- **Entity–Document ($A_{ED}$):** $93 \times 40$
- **Entity–Topic ($A_{ET}$):** $93 \times 12$
- **Entity–Entity ($A_{EE}$):** $93 \times 93$

