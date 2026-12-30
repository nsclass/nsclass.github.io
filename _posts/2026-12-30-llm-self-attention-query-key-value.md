---
layout: single
title: "LLM - Self-Attention Explained: Query, Key, Value and the Context Vector"
date: 2026-12-30 09:00:00.000000000 -05:00
type: post
parent_id: "0"
published: true
password: ""
status: publish
categories:
  - ai
  - llm
  - python
permalink: "2026/12/30/llm-self-attention-query-key-value"
---

Take the sentence "The cat slept because it was tired." To make sense of "it", a language model has to connect it to "cat". Self-attention is the mechanism that lets it do that: each token looks at the other tokens, decides how relevant each one is, and pulls in information from the relevant ones.

The whole computation is one line:

```text
Attention(Q, K, V) = softmax(Q · Kᵀ / √dₖ) · V
```

## Query, key and value

Each token enters the attention layer as a vector (an embedding). The layer multiplies that vector by three learned weight matrices to produce three new vectors:

| Vector | Computed as | Role |
|---|---|---|
| **Query** | `x · W_q` | What the current token is looking for in the other tokens |
| **Key** | `x · W_k` | What each token offers to be matched against the query |
| **Value** | `x · W_v` | The information each token contributes once it is matched |

A search engine is a useful comparison. The query is what you type, the keys are the page titles it is matched against, and the values are the page contents you get back. The difference is that attention doesn't pick one winner. It returns a blend of all the values, weighted by how well each key matched.

`W_q`, `W_k` and `W_v` are learned during training, and the same three matrices are used for every token.

## From scores to the context vector

For one query token, there are four steps:

1. **Score.** Take the dot product of the query with every key. A larger score means a better match.
2. **Scale.** Divide each score by `√dₖ`, where `dₖ` is the length of the key vector.
3. **Normalize.** Apply softmax, which turns the scores into positive weights that sum to 1.
4. **Blend.** Multiply each value by its weight and add them up. The result is the **context vector**.

### A worked example

Here are three tokens, "cat", "slept" and "it", with 2-dimensional queries, keys and values. I picked the numbers by hand to keep the arithmetic easy; a real model learns them. The query for "it" is `[2, 0]`:

| Token | Key | Value | Score (q · k) | Score / √2 | Weight |
|---|---|---|---|---|---|
| cat | `[2, 0]` | `[1, 0]` | 4 | 2.83 | **0.89** |
| slept | `[0, 2]` | `[0, 1]` | 0 | 0 | 0.05 |
| it | `[0, 0]` | `[0.5, 0.5]` | 0 | 0 | 0.05 |

The context vector for "it" is the weighted sum of the values:

```text
0.89 · [1, 0] + 0.05 · [0, 1] + 0.05 · [0.5, 0.5] ≈ [0.92, 0.08]
```

The value of "it" on its own was `[0.5, 0.5]`. Its context vector is now close to the value of "cat".

### Why divide by √dₖ?

Dot products grow with vector length. I sampled 100,000 pairs of random vectors, with each component drawn from a standard normal distribution, and measured the spread of their dot products:

| dₖ | Std. dev. of q · k | After dividing by √dₖ |
|---|---|---|
| 4 | 2.0 | 1.0 |
| 64 | 8.0 | 1.0 |
| 1024 | 31.9 | 1.0 |

Without scaling, large scores push softmax towards putting nearly all the weight on one token. Its gradients are then close to zero, and training slows down.

## The code

In practice, every token's context vector is computed at once with matrix multiplication. This NumPy version uses the same numbers as the worked example:

```python
import numpy as np

np.set_printoptions(precision=2, suppress=True)

def softmax(x):
    e = np.exp(x - x.max(axis=-1, keepdims=True))
    return e / e.sum(axis=-1, keepdims=True)

def self_attention(X, W_q, W_k, W_v, causal=False):
    Q, K, V = X @ W_q, X @ W_k, X @ W_v
    scores = Q @ K.T / np.sqrt(K.shape[-1])   # (tokens, tokens)
    if causal:                                # hide later tokens
        future = np.triu(np.ones_like(scores, dtype=bool), k=1)
        scores = np.where(future, -np.inf, scores)
    weights = softmax(scores)                 # each row sums to 1
    return weights, weights @ V               # one context vector per row

X = np.eye(3)                                    # one row per token: cat, slept, it
W_q = np.array([[1., 1.], [2., 0.], [2., 0.]])
W_k = np.array([[2., 0.], [0., 2.], [0., 0.]])
W_v = np.array([[1., 0.], [0., 1.], [.5, .5]])

for causal in (False, True):
    weights, context = self_attention(X, W_q, W_k, W_v, causal)
    print(f"causal={causal}\nweights\n{weights}\ncontext\n{context}")
```

Output:

```text
causal=False
weights
[[0.45 0.45 0.11]
 [0.89 0.05 0.05]
 [0.89 0.05 0.05]]
context
[[0.5  0.5 ]
 [0.92 0.08]
 [0.92 0.08]]
causal=True
weights
[[1.   0.   0.  ]
 [0.94 0.06 0.  ]
 [0.89 0.05 0.05]]
context
[[1.   0.  ]
 [0.94 0.06]
 [0.92 0.08]]
```

Each row of `weights` belongs to one query token, and each column to one token being attended to. The last row is the "it" example from above.

## Which tokens can be attended to?

A GPT-style LLM is trained to predict the next token, so a token must not see the ones that come after it. The **causal mask** enforces this by setting those scores to `-inf` before softmax, which makes their weights exactly 0. In the `causal=True` output, "cat" can attend only to itself, "slept" to the first two tokens, and "it" to all three.

Encoder models such as BERT skip this mask, so every token can attend to the whole input.

## What the context vector gives you

The context vector represents the query token in light of all the input tokens it can attend to. It condenses the most relevant information into one fixed-size vector, however long the input is. Later layers build on it, and the final layer's output at the last position is used to predict the next token.

Self-attention has two big advantages over recurrent networks (RNNs), which read a sequence one step at a time:

- **Direct access at any distance.** Every token can draw directly on any other available token, however far apart they are. An RNN has to carry that information through every step in between.
- **Parallel computation.** All positions can be processed at once, which suits GPUs well. This applies to training and to reading the prompt; when generating text, an LLM still produces its output one token after another.

The cost is that every token is compared with every other token, so the number of scores grows with the square of the input length.

## What a real LLM adds

- **Multiple heads.** Each layer runs several attention computations in parallel, each with its own `W_q`, `W_k` and `W_v`, and combines the results. Different heads can learn to track different relationships.
- **Position information.** Attention scores alone don't account for word order, so models add it separately, for example with rotary position embeddings (RoPE).
- **Many layers.** Only the first layer works on the raw embeddings. Each later layer computes its queries, keys and values from the output of the layer before it.

## Summary

- Query, key and value are three learned projections of the same token vector: what it looks for, what it can be matched on, and what it contributes.
- Dot products give scores, `√dₖ` keeps them in a sensible range, and softmax turns them into weights that sum to 1.
- The context vector is the weighted sum of the values: the token's representation, informed by the tokens it can attend to.
- Every token reaches any other available token directly, and all positions are computed in parallel.
