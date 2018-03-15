The Nearist Client API is fairly straightforward.

The basic commands are:
* `open(ip_address, port_number)` - Establish a connection to your reserved Nearist appliance.
* `set_read_count(k)` - Set the number of nearest neighbors to return for a k-NN search.
* `load_dataset_file(filename, dataset_name)` - Load your dataset vectors (to be searched).
* `results = query(query_vectors)` - Submit one or more query vectors for search and retrieve the results.

Additional documentation can be found in the function header comments in `Client.py`.