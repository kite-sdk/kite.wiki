<a name="top" />
The Kite Dataset command line interface (CLI) provides utility commands that let you quickly create a schema and dataset, import data from a CSV file, then view the results.
***
* [Top](#top) (back to the top of this page)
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
##csv-schema
Use `csv-schema` to generate an Avro schema from a comma separated value (CSV) file.

### Syntax

`dataset [general options] csv-schema <sample csv path> [command options]`


###Options
`--skip-lines`

The number of lines to skip before the start of the CSV data. Default is 0.

`--quote`

Quote character in the CSV data file. Default is the double-quote (").

`--delimiter`

Delimiter character in the CSV data file. Default is the comma (,).

`--escape`

Escape character in the CSV data file. Default is the backslash (\).

 * `--class, --record-name`

A class name or record name for the schema result. This value is required.

`-o, --output`

Save schema avsc to path

`--no-header`

The CSV data file does not have header information in the first line of the file. Fields are given default names *field_0*, *field_1,...field_n*.

`--minimize`

Minimize schema file size (default: false)

###Examples:

Print the schema to standard out:

`dataset csv-schema sample.csv --class Sample`

Write the schema to sample-schema.avsc:

`dataset csv-schema sample.csv -o sample-schema.avsc`

***
* [Top](#top) (back to the top of this page)
* [csv-schema](#csvSchema) (create a schema from a CSV data file)
* [obj-schema](#objSchema) (create a schema from a Java object)
* [create](#create) (create a dataset based on an existing schema)
* [schema](#schema) (view the schema for an existing dataset)
* [csv-import](#csvImport) (import a CSV data file)
* [show](#show) (show the first _n_ records of a dataset)
* [delete](#delete) (delete a dataset)
* [help](#help) (get help for the dataset command in general or a specific command)

***
