_MapReduce_ is a framework for processing large datasets in parallel using lots of computers (nodes) running in a cluster, behaving as if they were one big computer.

You can extend the Mapper class with your own instructions for how to handle input. You might think of the map method as a data extractor that pulls and organizes values from the input source. 

During the _map_ process, the master node instructs worker nodes to process their local input data. Hadoop performs a _shuffle_ process, where each worker node passes its results to the appropriate _reducer_ node. The master node collects the results of all the reducer nodes and computes the answer to the overall query.

You can extend the Reducer class with your own output instructions. You can think of the reduce method as a "summarizer," gathering the results from the map method and generating useful output.

While it makes sense to think of the map and reduce processes in sequential terms, there might be some overlap at runtime. For example, if all of the output for the same key value is available from the map nodes, that data can be distributed to the reduce nodes, even though the map phase is not completely finished.

## A Parable
Hadoop recently released an eponymous product to market, a roasted groat cereal with treat disguises: purple circles, yellow triangles, orange hexagons, blue squares, green octagons, and red rhombuses.

![Hadoop Cereal with unexpected delights.](https://raw.githubusercontent.com/DennisDawson/KiteImages/master/hadoops.png)

He wondered what the actual distribution of candy elements was in the real world, as he wanted to ensure that they were getting equal representation in every bowlful. Being inherently lazy, Hadoop called up his friends and relatives, and asked them to count up the candy bits in the box of cereal in their cupboard.

![Happy Hadoops taking their cereal boxes](https://raw.githubusercontent.com/DennisDawson/KiteImages/master/cerealStampede.png)

When all of the individuals had sorted and counted (mapped) the contents of their own boxes, they sent the results to Hadoop's direct subordinates, Reed and Deuce. Reed got the results for the purple circles, yellow triangles, and orange hexagons. Deuce got the results for the blue squares, green octagons, and red rhombuses.

![Many Hadoopy returns.](https://raw.githubusercontent.com/DennisDawson/KiteImages/master/mapReturns.png)

Hadoop then redistributed the sorted purple circles, yellow triangles, orange hexagons, blue squares, green octagons, and red rhombuses to his friends and relatives.

![Do the shuffle!](https://raw.githubusercontent.com/DennisDawson/KiteImages/master/shuffle.png)

Reed and Deuce divided sum of each candy element by the number of cereal boxes, and were able to compute an average number of each type of candy in a typical box of Hadoops!

By spreading the workload around, Hadoop was able to map all of the values and reduce the data to a set of averages quickly and accurately, without unduly taxing anyone in his cluster.




