The biggest distinction, in terms of API interaction, between a k-NN implementation in software and the Nearist platform is in the management of the dataset vectors. 

In order for you reference vectors to be searchable, they must first be transferred to the Nearist appliance, and then loaded into the memories of the Nearist Vector Comparison Units (VCUs).

The Nearist Client API provides two methods for loading your dataset:

1. Loading the dataset vectors directly through the API.
2. Loading the dataset vectors from a file stored on the appliance hard disk, which can be transferred there via FTP.

Loading the vectors through the API is the simplest, but the FTP approach provides a number of advantages, especially for the kinds of large datasets which Nearist hardware is generally applied to.

## FTP Server and HDF5 Format

Transferring your dataset via FTP provides a number of conveniences, such as:
* Displaying progress, upload speed, and ETA for the transfer.
* File management on the appliance.
* Ability to resume interrupted uploads.

Your reserved appliance includes a hard disk directory which only you can access via your FTP login.

Your dataset vectors should be stored in the HDF5 file format. An example of storing to HDF5 with the h5py library can be seen [here](https://github.com/nearist/nearist/blob/master/datasets/MNIST/map_to_integers.py#L47).

Once you have transferred the dataset file to the appliance hard disk, it can be loaded directly from the appliance hard disk using the `load_dataset_file` method. For example:

`c.load_dataset_file(filename='/nearist-datasets/mnist/X_train_uint8.h5',
                     dataset_name='X_train')`

## Dataset Persistence
Once your dataset has been loaded into the VCU memories, it will stay loaded until either you load a different dataset or call the `reset()` method. The dataset will remain in memory even across connections to the appliance--calls to `open` and `close` _do not_ clear the VCU memory contents. This enables you, for instance, to run your Python code multiple times and only actually load the dataset on the first run.

## Modifying a Loaded Dataset
Nearist plans to implement functions for adding, replacing, and deleting loaded dataset vectors. That is, the ability to modify the loaded dataset contents without reloading the entire dataset. These will be available in the initial public release of the Nearist platform.