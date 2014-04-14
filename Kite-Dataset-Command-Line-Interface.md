<a name="top" />
The Kite Dataset command line interface (CLI) provides utility commands that let you quickly create a schema and dataset, import data from a CSV file, then view the results.
***

* [csv-schema](#csvSchema) (create a schema from a CSV data file)
* [obj-schema](#objSchema) (create a schema from a Java object)
* [create](#create) (create a dataset based on an existing schema)
* [schema](#schema) (view the schema for an existing dataset)
* [csv-import](#csvImport) (import a CSV data file)
* [show](#show) (show the first _n_ records of a dataset)
* [delete](#delete) (delete a dataset)
* [help](#help) (get help for the dataset command in general or a specific command)

***
<a name="csvSchema" />
#csv-schema
Use `csv-schema` to generate an Avro schema from a comma separated value (CSV) file.

##Syntax

`dataset [general options] csv-schema <sample csv path> [command options]`

##Options
`--skip-lines`

The number of lines to skip before the start of the CSV data. Default is 0.

`--quote`

Quote character in the CSV data file. Default is the double-quote (").

`--delimiter`

Delimiter character in the CSV data file. Default is the comma (,).

`--escape`

Escape character in the CSV data file. Default is the backslash (\).

`--class, --record-name`

A class name or record name for the schema result. This value is **required**.

`-o, --output`

Save schema avsc to path.

`--no-header`

Use this option when the CSV data file does not have header information in the first line. Fields are given the default names *field_0*, *field_1,...field_n*.

`--minimize`

Minimize schema file size by eliminating white space.

##Examples

Print the schema to standard out: `dataset csv-schema sample.csv --class Sample`

Write the schema to sample-schema.avsc: `dataset csv-schema sample.csv -o sample-schema.avsc`

***

[Top](#top) | [csv-schema](#csvSchema) | [obj-schema](#objSchema) | [create](#create) | [schema](#schema) | [csv-import](#csvImport) | [show](#show) | [delete](#delete) | [help](#help)

***

<a name="objSchema" />
#obj-schema
Build a schema from a Java class.
##Syntax

`dataset [general options] obj-schema <class name> [command options]`

##Options

`-o, --output`

Save schema in Avro format to a given path.

`--jar`

Add a jar to the classpath used when loading the Java class.

`--lib-dir`

Add a directory to the classpath used when loading the Java class.

`--minimize`

Minimize schema file size by eliminating white space.

##Examples

Create a schema for an example User class:
`dataset obj-schema org.kitesdk.cli.example.User`

Create a schema for a class in a jar:
`dataset obj-schema com.example.MyRecord --jar my-application.jar`

Save the schema for the example User class to user.avsc:
`dataset obj-schema org.kitesdk.cli.example.User -o user.avsc`

***

[Top](#top) | [csv-schema](#csvSchema) | [obj-schema](#objSchema) | [create](#create) | [schema](#schema) | [csv-import](#csvImport) | [show](#show) | [delete](#delete) | [help](#help)

***

#create
After you have generated an Avro schema, you can use `create` to make an empty dataset.

##Usage

`dataset [general options] create <dataset name> [command options]`

##Options

`-d, --directory`

The root directory of the dataset repository. Optional if using HCatalog for metadata storage.

`--use-hcatalog`

The dataset is stored in the filesystem by default. Use this switch to store the dataset in HCatalog.

`-s, --schema`

The file containing the Avro schema. This value is **required**.

`-f, --format`

By default, the dataset is created in Avro format. Use this switch to set the format to Parquet (`-f parquet`).

##Examples:

Create dataset "users" in Hive: `dataset create users --schema user.avsc`

Create dataset "users" using parquet: `dataset create users --schema user.avsc --format parquet`

***

[Top](#top) | [csv-schema](#csvSchema) | [obj-schema](#objSchema) | [create](#create) | [schema](#schema) | [csv-import](#csvImport) | [show](#show) | [delete](#delete) | [help](#help)

***
<a name="schema" />
#schema

Show the schema for a dataset.

##Syntax

`dataset [general options] schema <dataset name> [command options]`

##Options

`-d, --directory`

The root directory of the dataset repository. Optional if you are using HCatalog for metadata storage.

`--use-hcatalog`

By default, dataset metadata is stored in the file system. Use this switch to store dataset metadata in HCatalog.

`--minimize`

Minimize schema file size by eliminating white space.

`-o, --output`

Save schema in Avro format to a given path.

##Examples:

Print the schema for dataset "users" to standard out: `dataset schema users`

Save the schema for dataset "users" to user.avsc: `dataset schema users -o user.avsc`

***

[Top](#top) | [csv-schema](#csvSchema) | [obj-schema](#objSchema) | [create](#create) | [schema](#schema) | [csv-import](#csvImport) | [show](#show) | [delete](#delete) | [help](#help)

***
<a name="csvImport" />
#csv-import

Copy CSV records into a dataset.

##Syntax
`dataset [general options] csv-import <csv path> <dataset name> [command options]`

##Options

`-d, --directory`

The root directory of the dataset repository. Optional if using HCatalog for metadata storage.

`--use-hcatalog`

By default, dataset metadata is stored in the file system. Use this switch to store the dataset metadata in HCatalog.

`--escape`

Escape character. Default is backslash (\).

`--delimiter`

Delimiter character. Default is comma (,).

`--quote`

Quote character. Default is double quote (").

`--skip-lines`


Lines to skip before CSV start (default: 0)

`--no-header`

Use this option when the CSV data file does not have header information in the first line. Fields are given the default names *field_0*, *field_1,...field_n*.

##Examples

Copy the records from `sample.csv` to a dataset named "sample": `dataset csv-import csv-import path/to/sample.csv sample`

***

[Top](#top) | [csv-schema](#csvSchema) | [obj-schema](#objSchema) | [create](#create) | [schema](#schema) | [csv-import](#csvImport) | [show](#show) | [delete](#delete) | [help](#help)

***
<a name="show" />
#Show

Print the first n records in a Dataset

##Syntax
`dataset [general options] show <dataset name> [command options]`

##Options

`-d, --directory`

The root directory of the dataset repository. Optional if using Hive for metadata storage.

`--use-hive`

By default, dataset metadata is stored in Hive. Set this switch to false to use the file system (`--use-hive false`).

`-n, --num-records`

The number of records to print (default: 10)

  Examples:

    # Show the first 10 records in dataset "users":
    dataset show users

    # Show the first 50 records in dataset "users":
    dataset show users -n 50

***

[Top](#top) | [csv-schema](#csvSchema) | [obj-schema](#objSchema) | [create](#create) | [schema](#schema) | [csv-import](#csvImport) | [show](#show) | [delete](#delete) | [help](#help)

***