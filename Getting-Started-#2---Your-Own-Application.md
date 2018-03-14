Once you have successfully run an existing example, you can start applying Nearist hardware to your own k-NN application.

Working with the Nearist Client API is generally self-explanatory--it consists of simply connecting to an appliance, loading a dataset, and then performing queries. 

There are three important steps which require more explaining:

1. Integer Mapping
2. FTP Server and HDF5 Format
3. Substituting L1 Distance 

## Integer Mapping
Nearist hardware operates on 8 or 16-bit integers rather than floating point values in order to increase the number of distance calculators available in the appliance, which in turn increases the search performance of the appliance.

In our experiments on a number of datasets, conversion from float to int has little or no impact on accuracy, provided that a good mapping function is used. 

We have provided an introduction to integer mapping here (TODO - This article is coming soon).

## FTP Server and HDF5 Format
Nearist appliances are typically applied to large datasets of reference vectors. While it's possible to transfer your dataset vectors to the appliance through the Client API, we recommend using an FTP client instead. 

FTP provides a number of conveniences, such as:
* Displaying progress, upload speed, and ETA.
* File management on the appliance.
* Ability to resume interrupted uploads.

Your reserved appliance includes a hard disk directory which only you can access via your FTP login.

Your dataset vectors should be stored in the HDF5 file format. The filename is entirely up to you, but the vectors should be stored in an HDF5 dataset named 'dataset'. An example of this can be seen [here](https://github.com/nearist/nearist/blob/master/datasets/MNIST/map_to_integers.py#L47).

## Substituting L1 Distance
Nearist hardware supports the L1 distance instead of L2 or Cosine for the same reason as supporting integers--it increases the calculator density, and therefore the overall performance of the system.

In our experiments on a nubmer of datasets, we see little or no difference in accuracy using L1 distance. Read more about this in our blog post here. (TODO - Link available soon).