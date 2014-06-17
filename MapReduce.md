_MapReduce_ is a framework for processing large datasets in parallel using lots of computers (nodes) running in a cluster, behaving as if they were one big computer. 

You can extend the Mapper class with your own instructions for how to handle input. You might think of the map method as a data extractor that pulls and organizes values from the input source. 

During the _map_ process, the master node instructs worker nodes to process their local input data. Hadoop performs a _shuffle_ process, where each worker node passes its results to the appropriate _reducer_ node. The master node collects the results of all the reducer nodes and computes the answer to the overall query.

You can extend the Reducer class with your own output instructions. You can think of the reduce method as a "summarizer," gathering the results from the map method and generating useful output.

While it makes sense to think of the map and reduce processes in sequential terms, there might be some overlap at runtime. For example, if all of the output for the same key value is available from the map nodes, that data can be distributed to the reduce nodes, even though the map phase is not completely finished.

## A Parable
Hadoop recently released an eponymous product to market, a roasted groat cereal with treat disguises: purple circles, yellow triangles, orange hexagons, blue squares, green octagons, and red rhombuses.

![Hadoop Cereal with unexpected delights.](https://raw.githubusercontent.com/DennisDawson/KiteImages/master/hadoops25percent.png)

He wondered what the actual distribution of candy elements was in the real world, as he wanted to ensure that they were getting equal representation in every bowlful. Being inherently lazy, Hadoop called up his friends and relatives, and asked them to count up the candy bits in the box of cereal in their cupboard.
![Raiding the cupboard.](https://raw.githubusercontent.com/DennisDawson/KiteImages/master/cupboard.png)

When all of the individuals had sorted and counted (mapped) the contents of their own boxes, they sent the results to Hadoop's direct subordinates, Reed and Deuce. Reed got the results for the purple circles, yellow triangles, and orange hexagons. Deuce got the results for the blue squares, green octagons, and red rhombuses.

![Reed and Deuce.](https://raw.githubusercontent.com/DennisDawson/KiteImages/master/reed_deuce.png)

Reed and Deuce divided the sum of each candy element by the number of cereal boxes, and computed an average number of each type of candy in a typical box of _Hadoops!_ cereal.

By spreading the workload around and working in parallel, Hadoop and his friends were able to accomplish this cereal task quickly and accurately, without unduly taxing anyone in his cluster.

##An Example

Here's a flowchart for a MapReduce application that tallies the results in the not very popular "America Yodels" television talent contest.

![Americans Yodel!](https://raw.githubusercontent.com/DennisDawson/KiteImages/master/AmericaYodels.png)

The input data consists of the names of the contestants and one vote apiece.

The mappers scan the input, extract the votes, and group them together.

Hadoop performs the shuffle phase, where the intermediate results are sent directly to the correct reducer for processing. Hadoop does the shuffle for you automagically. In this example, the votes for Jenny and Jerry are sent to one reducer, the votes for Jimmy and Johnny are sent to the second reducer.

The reducers summarize the data and send the results to the master node, which compiles the information and presents it in its final form.

##A Sample

You can map and reduce data based on a variety of criteria. A common example is the WordCount class in Java. As the name suggests, this sample class maps (extracts) the words in your input and reduces (summarizes) the results with a count of the number of instances of each word. This version of WordCount has been implemented to take advantage of the new features of MapReduce2.

###Hello MapReduce
[WordCount version one, unsullied source code.](WordCount-version-one)



