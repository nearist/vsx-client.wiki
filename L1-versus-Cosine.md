The Cosine similarity is a similarity metric for comparing vectors that measures the cosine of the angle between them. 

The Cosine similarity between two vectors a and b is found by calculating their dot product, and dividing this by their magnitudes:

![Equation for cosine similarity](http://mccormickml.com/assets/cosine_l1/cosine_similarity.png)

The Cosine similarity ignores the magnitudes of the vectors, and instead looks solely at their direction. This property is useful in applications where the magnitude of the vectors is irrelevant and can confuse the comparison. For example, when comparing term frequency vectors for two documents, the cosine similarity normalizes for document length.

When using the Cosine similarity for comparing or sorting distance values (as with k-Nearest Neighbors), the Euclidean distance provides the equivalent _ordering_ of results, provided that all vectors are normalized prior to calculating the Euclidean distances. To restate this, Cosine similarity and L2 produce different distance values, but yield the same ordering of results in a k-NN search if all vectors are normalized. We will prove this mathematically in a later section.

Given that L2 provides the same results order, and that the L1 distance is a good approximation for L2, it follows that L1 can be a good approximation for cosine similarity.

## Experimental Results
In our experiments on the MNIST dataset with different distance metrics [here](https://github.com/nearist/nearist/tree/master/benchmarks/MNIST), we found that the Cosine distance achieved 98.42% accuracy, while L1 achieved 98.45%.

