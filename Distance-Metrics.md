The Nearist hardware is able to support a variety of distance metrics, including:

* L1 or "Manhattan" distance
* Hamming distance
* Jaccard distance
* Bit-wise AND

Nearist hardware supports the L1 distance as an alternative to L2 distance and Cosine similarity. Because L1 distance only requires addition and subtraction, and not multiplication, it can be implemented with fewer transistors in hardware. This allows Nearist to include more distance calculators per VCU, and thereby increases the overall performance of the system.

In our experiments on a nubmer of datasets, we observe little or no difference in accuracy using L1 distance in place of L2 or Cosine. 

TODO - Table of experimental results

TODO - Link to more thorough discussion pages