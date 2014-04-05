This is the landing page for new Cloudera Kite documentation in progress.

#Data Module Overview
The primary actors in the Data module are:
* entities
* schemas
* dataset descriptors
* dataset repositories
* datasets
* dataset readers
* dataset writers
* metadata providers

Many of these objects are interfaces, permitting multiple implementations, each with different functionality. The current release contains an implementation of each of these components for the Hadoop FileSystem abstraction (found in the org.kitesdk.data.filesystem package), for Hive (found in the org.kitesdk.data.hcatalog package), and for HBase (see the section about Dataset Repository URIs for how to access it).

While, in theory, any implementation of Hadoop’s FileSystem abstract class is supported by the Kite Data module, only the local and HDFS filesystem implementations are tested and officially supported.

#Entities

An entity is a single record in a dataset. The name _entity_ is a better term than _record_, because _record_ sounds as if it is a simple list of primitives, while _entity_ evokes the notion of a Plain Old Java Object as you would find in a JPA class (see [JPA Entity in Wikipedia.org](https://en.wikipedia.org/wiki/Java_Persistence_API#Entities)). That said, _entity_ and _record_ are often used interchangeably when talking about datasets. 

Entities can be simple types, representing data structures with a few string attributes, or as complex as necessary.

Best practices are to define the output for your system, identifying all of the field values required to produce the report or analytics results you want from your system. Once you identify your required fields, you define one or more related entities where you store the information you need to create your output. Define the format and structure for your entities using a schema.

#Schemas

A schema defines the field names and datatypes for a dataset. Kite relies on an Apache Avro schema definition stored with each dataset. For example, this is the schema definition for a table listing movies from the [put in all the disclaimers and stuff] dataset.

***

![Schema for the movies dataset.](https://raw.githubusercontent.com/DennisDawson/KiteImages/master/movieSchema.png)

***
The goal is to get the schema into this format and stored with the dataset. To get the schema into the correct format, you can enter it directly, import an *.avsc file, or infer the schema from an existing data file. The following links take you to an example for each of these approaches. Choose one that fits your needs.

* Inferring a schema from a Java class
* Inferring a schema from an Avro data file
* Importing an Avro *.avsc schema

#Dataset Descriptor
* What is a dataset descriptor, and why do you need one?

#Dataset Repository
* Loading data from CSV
* Loading data with Flume

#Viewing Your Data
* Viewing with CLI
* Viewing with Impala

#Querying Your Data
* Query with Hive 