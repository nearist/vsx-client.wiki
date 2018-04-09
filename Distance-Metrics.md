The Nearist hardware is able to support a variety of distance metrics, including:

* L1 or "Manhattan" distance
* Hamming distance
* Jaccard distance
* Bit-wise AND

Nearist hardware supports the L1 distance as an alternative to L2 distance and Cosine similarity. Because L1 distance only requires addition and subtraction, and not multiplication, it can be implemented with fewer transistors in hardware. This allows Nearist to include more distance calculators per VCU, and thereby increases the overall performance of the system.

In our experiments on a nubmer of datasets, we observe little or no difference in accuracy using L1 distance in place of L2 or Cosine. For example, in our MNIST experiment([here](https://github.com/nearist/nearist/tree/master/datasets/MNIST) and [here](https://github.com/nearist/nearist/blob/master/benchmarks/MNIST)) we saw the following results:

<table>
  <tr>  <th>Dataset</th>   <th>L1</th>    <th>L2</th>  <th>Cosine</th> </tr>

  <tr>  <td>MNIST</td>   <td>98.51%</td>    <td>98.51%</td>  <td>98.42%</td> </tr>    
</table>

See [here](https://github.com/nearist/nearist/blob/master/benchmarks/MNIST) for a more detailed discussion of the MNIST results.

[This page](https://github.com/nearist/nearist/wiki/L1-versus-L2) discusses the difference between L1 and L2 in detail.


Academic Findings

A number of academic publications have investigated the relative performance of different distance metrics under the KNN algorithm. For example, Chomboon and colleagues (Chomboon et al., 2015) compared eleven different distance metrics across eight different data distributions and found that L1 (aka "cityblock") consistently had one of the highest classification accuracies:







Chomboon, K., Pasapichi, C., Pongsakorn, T., Kerdprasop, K., & Kerdprasop, N. (2015). An empirical study of distance metrics for k-nearest neighbor algorithm. In The 3rd International Conference on Industrial Application Engineering 2015 (pp. 280–285).

