We provide source code for a number of example applications of Nearist's hardware. These are provided as starting points for your own applications and for benchmarking purposes.

## Structure
Every example is divided into three parts:

1. **Dataset Creation** - Generating the feature vectors for the example.
2. **Nearist Implementation** - The example k-NN application implemented using Nearist hardware.
3. **Benchmarks** - Alternate implementations of the application for comparison and benchmarking purposes.

Each of the above three parts of an application can be found in a separate parent directory within the Nearist repository. For instance, for the MNIST example, you will find:

* `/datasets/MNIST/` 
    * Source code for generating the feature vectors for the MNIST images.
    * Detailed documentation for the dataset generation in the README.
    * Source code for mapping the floating point feature values into integers.
* `/python/examples/MNIST/` 
    * Source code for running k-NN classification of the MNIST dataset using Nearist hardware.
    * An introduction to the MNIST benchmark and detailed documentation of the Nearist implementation in the README. 
* `/benchmarks/MNIST/`
    * Source code for performing k-NN classification using alternate platforms such as scikit-learn or ANN libraries such as Annoy.
    ** Detailed documentation for the alternate implementations in the README.

## Examples

We currently have the following examples implemented for you to inspect and try:

* [MNIST](https://github.com/nearist/nearist/tree/master/python/examples/MNIST) - k-NN classification of hand-written digits.
* [word2vec Analogies Test](https://github.com/nearist/nearist/tree/master/python/examples/word2vec_analogies) - Analogy completion using 1-NN searches on Google's pre-trained word2vec model.
* [Wikipedia Similarity Search](https://github.com/nearist/nearist/tree/master/python/examples/wikipedia_search) - Search Wikipedia for articles which are conceptually similar to a given article.

