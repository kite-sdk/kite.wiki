'MapReduce' is a framework for processing huge datasets in parallel using lots of computers (nodes), all running in a cluster, behaving as if they were one big computer.

You can extend the Mapper class with your own instructions for how to handle input. You might think of the map method as a data extractor, pulling, modifying, and organizing values from the input source. 

During the _map_ process, the master node divides the input data into subsets and distributes it to the worker nodes. Worker nodes might even distribute the work themselves, to other nodes in a tree structure. The worker nodes process their piece of the data, then pass it to the node that assigned the task. Ultimately, all of the processed data winds up back at the master node.

The next phase is the magical "shuffle" process. 

During the _reduce_ process, the master node collects the results of all the subtasks and combines them in a way that provides the answer to the overall query. The reduce process can also be distributed to worker nodes to increase efficiency.

You can extend the Reducer class with your own output instructions. You can think of the reduce method as a "summarizer," gathering the results from the map method and generating useful output.

While it makes sense to think of the map and reduce processes in sequential terms, there might be some overlap at runtime. For example, if all of the output for the same key value is available from the map nodes, that data can be distributed to the reduce nodes, even though the map phase is not completely finished.
