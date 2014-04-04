This is the landing page for new Cloudera Kite documentation in progress.

#Data Module Overview
The primary actors in the Data module are entities, dataset repositories, datasets, dataset readers, dataset writers, and metadata providers. Most of these objects are interfaces, permitting multiple implementations, each with different functionality. The current release contains an implementation of each of these components for the Hadoop FileSystem abstraction (found in the org.kitesdk.data.filesystem package), for Hive (found in the org.kitesdk.data.hcatalog package), and for HBase (see the section about Dataset Repository URIs for how to access it).

While, in theory, any implementation of Hadoop’s FileSystem abstract class is supported by the Kite Data module, only the local and HDFS filesystem implementations are tested and officially supported.

If you’re not already familiar with Avro schemas, now is a good time to go read a little more about them. You don’t have to worry about the details of how objects are serialized, but you must be able to specify the schema to which entities of a dataset must conform. The rest of this guide assumes you know how to define a schema.


#Defining a Schema
* [What is a schema, and why do you need one?](What is a schema, and why do you need one?)
* Inferring a schema from a Java class
* Inferring a schema from an Avro data file
* Importing an Avro *.avsc schema

#Defining a Dataset Descriptor
* What is a dataset descriptor, and why do you need one?

#Creating a Dataset Instance
* Loading data from CSV
* Loading data with Flume

#Viewing
* Viewing with CLI
* Viewing with Impala

#Querying Data
* Query with Hive 