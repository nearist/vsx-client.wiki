## Introduction

This page discusses why Nearist hardware uses integer data for vector comparisons instead of floating point data. We also show that mapping data to integer values does not significantly impact the accuracy as long as an appropriate mapping function was chosen. Lastly, we provide general recommendations about how to choose a mapping function to convert your floating point data into integer data.

## Why Use Integers?

To maximize the number of parallel calculators in Nearist hardware, we make a number of simplifications to the k-NN search which allow us to improve acceleration with minimal or no loss in accuracy. One important simplification is in the data precision: by using integer values instead of floating point values, Nearist hardware is able to perform vector comparisons at a much faster rate. Perhaps surprisingly, this occurs with minimal or no loss in accuracy. In our experiments, we have found that mapping 32-bit floating point feature values to lower precision 16-bit or even 8-bit integers can actually serve to remove noise from the features and improve accuracy.

For example, in this experiment, we compare the performance of floating point MNIST vectors obtained from a convolutional neural net against the same vectors that have been transformed to 8-bit integers. We find that across a number of different distance metrics the accuracy is nearly identical despite the loss in input data precision: