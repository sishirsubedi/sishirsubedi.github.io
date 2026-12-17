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


<div class="row">
    <div style="width: 90%; height: 90%;  align: left; max-width:400px; max-height:500px">
 {% include figure.liquid loading="eager" path="assets/img/proj13_hgat_model_trace.png"
 class="img-fluid rounded z-depth-1" %}
 </div>
</div>

<br>

Now let's look at the big picture across `HGAT` and `layers.py`—just the core idea at this stage:

- **Two main layers (`x1` and `x2`):**

  - **Layer 1:** Projects each node type into a shared hidden size (`128`), computes node-level attention across all node pairs, combines the three relation views per node type using type-level attention, and applies activation + dropout (`x1`).
  
  - **Layer 2:** Takes `x1` (now all in the same `128`-dim space) and aggregates across relations again with type-level attention to produce class log-probabilities (`x2`).


### Layer 1 is `GraphAttentionConvolution`

`HGAT/model/code/layers.py`.

`GraphAttentionConvolution(Module)` class is the first layer.


##### Step 1: Feature Projection

For all three groups (documents/topics/entities), pretrained embeddings are projected onto the same dimension:

```python
for i in range(self.ntype):
    h.append(torch.spmm(inputs_list[i], self.weights[i]))
```

```text
h = [
    tensor(40, 128),  # Documents
    tensor(12, 128),  # Topics
    tensor(93, 128)   # Entities
]
```

If we want to adjust weights, then that option is also available:

```python
if global_W is not None:
    for i in range(self.ntype):
        h[i] = torch.spmm(h[i], global_W)
```

Assuming `global_W` is $128 \times 128$:

- **Documents:** $(40, 128) \mathbin{@} (128, 128) = (40, 128)$
- **Topics:** $(12, 128) \mathbin{@} (128, 128) = (12, 128)$
- **Entities:** $(93, 128) \mathbin{@} (128, 128) = (93, 128)$

The dimensions remain unchanged, but the embedding values change.

##### Step 2: Combining Information Across Node Types

Next, since in our graph we have three types of nodes (documents, topics, and entities), how do we combine information from all these? We use the `Attention_NodeLevel` class for all three nodes, and the corresponding pair will be the other group including itself—i.e., document–document, document–topic, document–entities.

For example, here:

```python
self.att_list[t1](
    h[t1],
    h[t2],
    adj_list[t1][t2]
)
```

- `h[0] = (40, 128)` is document
- `h[1] = (12, 128)` is topic
- `adj_list[0][1] = (40, 12)` is document–topic relationship

Output is `(40, 128)`.

Similarly:

- `h[0] = (40, 128)` is document
- `h[2] = (93, 128)` is entities
- `adj_list[0][2] = (40, 93)` is document–entities relationship

Output is `(40, 128)`.

This way we will have $3 \times 3$ matrices in `outputs`:

```text
outputs = [
    [40×128, 40×128, 40×128],  # Documents
    [12×128, 12×128, 12×128],  # Topics
    [93×128, 93×128, 93×128]   # Entities
]
```

##### Inner call: Inside `Attention_NodeLevel`

To understand what is happening in `Attention_NodeLevel`:

```python
self.att_list = nn.ModuleList()

for i in range(self.ntype):
    self.att_list.append(Attention_NodeLevel(out_features, gamma))
```

- `self.att_list[0]` — Attention module for Documents
- `self.att_list[1]` — Attention module for Topics
- `self.att_list[2]` — Attention module for Entities

Now, how is attention happening:

```python
def forward(self, input1, input2, adj):
    h = input1  # 40x128
    g = input2  # 12x128

    N = h.size()[0]
    M = g.size()[0]
```

Here, for the Document–Topic pair:

- `N = 40` — Documents
- `M = 12` — Topics

```python
e1 = torch.matmul(h, self.a1).repeat(1, M)
```

- `self.a1.shape = (128, 1)`
- `(40 × 128) @ (128 × 1) = (40 × 1)`
- Each document gets one learned scalar score.

Combine the scores:

```python
e2 = torch.matmul(g, self.a2).repeat(1, N).t()
e = e1 + e2
e = self.leakyrelu(e)
```

Keep only connected neighbors:

```python
zero_vec = -9e15 * torch.ones_like(e)

adj_dense = adj.to_dense()

attention = torch.where(
    adj_dense > 0,
    e,
    zero_vec
)
```

- Calculate normalized attention weights
- Scale by the adjacency row sum

Combine learned attention with original adjacency:

```python
attention = torch.add(
    attention * self.gamma,
    adj_dense * (1 - self.gamma)
)
```

Generate the new document embedding:

```python
h_prime = torch.matmul(attention, g)
```

This was each node type gets three new embeddings:

- Doc–Doc $\to 40 \times 128$
- Doc–Topic $\to 40 \times 128$
- Doc–Entity $\to 40 \times 128$

- Topic–Doc $\to 12 \times 128$
- Topic–Topic $\to 12 \times 128$
- Topic–Entity $\to 12 \times 128$

- Entity–Doc $\to 93 \times 128$
- Entity–Topic $\to 93 \times 128$
- Entity–Entity $\to 93 \times 128$


##### Step 3: Aggregation

Once each node type has its 3 relation embeddings (`[40, 3, 128]` for documents, `[12, 3, 128]` for topics, `[93, 3, 128]` for entities), `self.at1[t1]` fuses those 3 relation views into a single vector per node using `SelfAttention`, followed by `F.relu_` and `F.dropout`, saving `self.emb = x1[0]`:

```text
x1 = [
    tensor(40, 128),  # Documents
    tensor(12, 128),  # Topics
    tensor(93, 128)   # Entities
]
```


### Layer 2 is `GraphConvolution`

We start Layer 2 with `x1` from Layer 1:

```text
x1 = [
    tensor(40, 128),  # Documents
    tensor(12, 128),  # Topics
    tensor(93, 128)   # Entities
]
```

Here, `dim_1st = 128` (`nhid`), and the Layer 2 output dimension is `dim_2nd` (assuming `nclass = 5` and `orphan = True` with `self.ntype = 3`, `dim_2nd = 5 + 3 - 1 = 7`).

##### Step 1: Feature Projection — **No** (Not a Separate Step Like Layer 1)

**No**, there is **no** separate initial projection loop or `global_W` at the start of Layer 2 because all three node types in `x1` are already in the same `128`-dimensional space. Instead, the projection from `128` to `dim_2nd` (`7`) happens inside `self.gc2[0]` (`GraphConvolution(dim_1st, dim_2nd, bias=True)`).

##### Step 2: Combining Information Across Node Types — How It Works in Layer 2

Unlike Layer 1 (`GraphAttentionConvolution` with `self.att_list` and `gamma`), Layer 2 uses a single shared `GraphConvolution` (`self.gc2[0]`)—not `Attention_NodeLevel`.

For each target node type `t1` (`0` = Document, `1` = Topic, `2` = Entity), Layer 2 loops over source node types `t2` (`0, 1, 2`), skips any `None` adjacency matrix, and runs:

```python
x_t1.append(self.gc2[idx](x1[t2], adj_list[t1][t2]))
```


##### Inputs and Output of `self.gc2[idx](x1[1], adj_list[0][1])`

The two inputs passed into `self.gc2[idx](x1[1], adj_list[0][1])` are:

* **`inputs` = `x1[1]`** (Topic features from Layer 1): shape `12 x 128`
* **`adj` = `adj_list[0][1]`** (Document–Topic adjacency matrix): sparse shape `40 x 12`

There is **no** `40 x 128` tensor passed in. The output shape is **`40 x 7`**:

1. `support = torch.spmm(inputs, self.weight)` $\to$ `(12, 128) @ (128, 7) = (12, 7)` (one `7`-dim vector per topic)
2. `output = torch.spmm(adj, support)` $\to$ `(40, 12) @ (12, 7) = (40, 7)` (one `7`-dim vector per document, aggregated from its connected topics)


Here, `x1[t2]` is the source node type's Layer 1 embedding, and `adj_list[t1][t2]` is the `(target x source)` adjacency matrix. That gives **three** projected matrices per target node type (one for each source relation):

- **Document (`t1 = 0`):**
  - `GraphConv(doc layer 1 emb, doc x doc adj)`
  - `GraphConv(topic layer 1 emb, doc x topic adj)`
  - `GraphConv(entity layer 1 emb, doc x entity adj)`
- **Topic (`t1 = 1`):**
  - `GraphConv(doc layer 1 emb, topic x doc adj)`
  - `GraphConv(topic layer 1 emb, topic x topic adj)`
  - `GraphConv(entity layer 1 emb, topic x entity adj)`
- **Entity (`t1 = 2`):**
  - `GraphConv(doc layer 1 emb, entity x doc adj)`
  - `GraphConv(topic layer 1 emb, entity x topic adj)`
  - `GraphConv(entity layer 1 emb, entity x entity adj)`

Note: each of these three matrices in `x_t1` is a relation-specific node representation (still one row per node in `t1`, with `dim_2nd` columns)—not a single "type-level embedding" for the whole type.

##### Step 3: Type-Level Attention (`SelfAttention` $\to$ `x2`)

Next, Layer 2 applies **type-level attention** across those three relation views for each target type `t1`:

```python
if self.type_attention:
    x_t1, weights = self.at2[t1](torch.stack(x_t1, dim=1))
else:
    x_t1 = reduce(torch.add, x_t1)
```

- `self.at2[t1]` learns how much weight to give each of the three relation views and combines them into one node representation per node in `t1` (or sums them if `type_attention=False`).
- There is **no** `F.relu_` or `F.dropout` on `x2[t1]`.
- If `self.write_emb` and `t1 == 0`, `self.emb2 = x2[0]` saves the document representation before the final activation.
- Finally, Layer 2 applies `F.log_softmax(x_t1, dim=1)` (or `torch.sigmoid` if `sigmoid=True`).

```text
x2 = [
    tensor(40, 7),  # Documents (main classification output)
    tensor(12, 7),  # Topics
    tensor(93, 7)   # Entities
]
```


### Loss & Output

`HGAT.forward(...)` returns `x2` (where `x2[0]` has shape `(40, 7)` for the 40 documents).

- **`x2[0]` (`40 x 7`)** is the main output for short text classification, with `5` target classes plus `2` orphan slots (`orphan=True` with `ntype = 3`).
- Because the model outputs `F.log_softmax(..., dim=1)`, training computes `F.nll_loss(output[0][idx_train], labels[idx_train])` (or cross-entropy) on the **labeled training indices** (`idx_train`), so only labeled documents contribute to the loss while all nodes still participate in graph propagation.

