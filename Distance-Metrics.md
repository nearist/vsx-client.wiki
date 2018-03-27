The Nearist hardware is able to support a variety of distance metrics, including:

* L1 or "Manhattan" distance
* Hamming distance
* Jaccard distance
* Bit-wise AND

Nearist hardware supports the L1 distance as an alternative to L2 distance and Cosine similarity. Because L1 distance only requires addition and subtraction, and not multiplication, it can be implemented with fewer transistors in hardware. This allows Nearist to include more distance calculators per VCU, and thereby increases the overall performance of the system.

In our experiments on a nubmer of datasets, we observe little or no difference in accuracy using L1 distance in place of L2 or Cosine. For example, in our MNIST experiment([here](https://github.com/nearist/nearist/tree/master/datasets/MNIST) and [here](https://github.com/nearist/nearist/blob/master/benchmarks/MNIST)) we saw the following results:

<table>
  <tr>  <th>Hardware</th>               <th>Metric</th>    <th>Algorithm</th>  <th>Dataset</th> <th>Time</th> <th>Accuracy</th>  </tr>
  <tr>  <td>Google Cloud 8 vCPUs, 30 GB memory</td>   <td>Floating Point, L2</td>  <td>KNN, k=10</td>  <td>Training set [55000 x 1024]
  Test set     [10000 x 1024]</td>  <td>13.768 seconds</td>  <td>98.41%</td> </tr>
  
  <tr>  <td>Google Cloud 8 vCPUs, 30 GB memory</td>   <td>Floating Point, L1</td>  <td>KNN, k=10</td>  <td>Training set [55000 x 1024]
  Test set     [10000 x 1024]</td>  <td>835.815 seconds</td>  <td>98.46%</td> </tr>
  
  <tr>  <td>Google Cloud 8 vCPUs, 30 GB memory</td>   <td>uint8, L1</td>  <td>KNN, k=10</td>  <td>Training set [55000 x 1024]
  Test set     [10000 x 1024]</td>  <td>826.867 seconds</td>  <td>98.51%</td> </tr>
  
  <tr>  <td>Google Cloud 8 vCPUs, 30 GB memory</td>   <td>uint8, L2</td>  <td>KNN, k=10</td>  <td>Training set [55000 x 1024]
  Test set     [10000 x 1024]</td>  <td>851.544 seconds</td>  <td>98.51%</td> </tr>

  <tr>  <td>Google Cloud 8 vCPUs, 30 GB memory</td>   <td>Floating Point, Cosine</td>  <td>KNN, k=10</td>  <td>Training set [55000 x 1024]
  Test set     [10000 x 1024]</td>  <td>14.743 seconds</td>  <td>98.42%</td> </tr>    
  
  <tr>  <td>Google Cloud 8 vCPUs, 30 GB memory</td>   <td>L2-Normalized Floating point, L1</td>  <td>KNN, k=10</td>  <td>Training set [55000 x 1024]
  Test set     [10000 x 1024]</td>  <td>856.562 seconds</td>  <td>98.45%</td> </tr>   
  
  <tr>  <td>Google Cloud 8 vCPUs, 30 GB memory</td>   <td>L2-Normalized uint8, L1</td>  <td>KNN, k=10</td>  <td>Training set [55000 x 1024] Test set [10000 x 1024]</td>  <td>855.451 seconds</td>  <td>98.46%</td> </tr>   
</table>

See [here](https://github.com/nearist/nearist/blob/master/benchmarks/MNIST) for a more detailed discussion of the MNIST results.