_MapReduce_ is a framework for processing large datasets in parallel using lots of computers (nodes) running in a cluster, behaving as if they were one big computer.

You can extend the Mapper class with your own instructions for how to handle input. You might think of the map method as a data extractor that pulls and organizes values from the input source. 

During the _map_ process, the master node divides the input data into subsets and distributes it to worker nodes. Worker nodes can, in turn, distribute their workload to other nodes in a tree structure. The worker nodes process their piece of the data per your instructions, then pass the results to the parent node that assigned the task. Ultimately, all of the processed data winds up back at the master node.

The next phase is the magical _shuffle_ process, which Hadoop performs for you. The input values are partitioned and assigned to one or more worker nodes for the _reduce_ process. The master node collects the results of all the subtasks and combines them in a way that provides the answer to the overall query.

You can extend the Reducer class with your own output instructions. You can think of the reduce method as a "summarizer," gathering the results from the map method and generating useful output.

While it makes sense to think of the map and reduce processes in sequential terms, there might be some overlap at runtime. For example, if all of the output for the same key value is available from the map nodes, that data can be distributed to the reduce nodes, even though the map phase is not completely finished.
## A Parable
For example, Hadoop recently released an eponymous product to market, a roasted triticale cereal with unexpectedly savory elements: purple circles, yellow triangles, orange hexagons, blue squares, green octagons, and red rhombuses.

![Hadoop Cereal with unexpected delights.](https://raw.githubusercontent.com/DennisDawson/KiteImages/master/hadoops.png)

He wondered what the actual distribution of candy elements was in the real world, as he wanted to ensure that they were getting equal representation in every bowlful. Being inherently lazy, Hadoop assembled a cluster of friends and relatives, gave each a box of cereal, asked them to count the savory delights in their box, and report back the results.

![Happy Hadoops taking their cereal boxes](https://raw.githubusercontent.com/DennisDawson/KiteImages/master/cerealStampede.png)

When all of the individuals had sorted and counted (mapped) the contents of their own boxes, they returned to Hadoop. 

![Many Hadoopy returns.](https://raw.githubusercontent.com/DennisDawson/KiteImages/master/mapReturns.png)

Hadoop then redistributed the sorted purple circles, yellow triangles, orange hexagons, blue squares, green octagons, and red rhombuses to his friends and relatives.

![Do the shuffle!](https://raw.githubusercontent.com/DennisDawson/KiteImages/master/shuffle.png)

He asked them to summarize the results (reduce the data) by dividing the total number of savory shapes by the number of cereal boxes, giving an average number of each type of savory item one should expect to find in each box.

By spreading the workload around, Hadoop was able to map all of the values and reduce the data to a set of averages quickly and accurately, without unduly taxing any one member of his cluster.




