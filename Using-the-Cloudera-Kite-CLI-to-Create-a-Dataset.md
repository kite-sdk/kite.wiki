Kite provides a set of tools that handle the basic legwork for creating a dataset, allowing you to focus on the specifics of the business problem you want to solve. This short tutorial walks you through the process of creating a dataset and viewing the results using the command line interface (CLI).

#Preparation

If you have not done so already, navigate to the kite-tools directory in a terminal window and enter the command `mvn install`. When the shell script is finished, navigate to the kite-tools/target directory.

##Creating a CSV Data File

If you have a CSV file sitting around waiting to be used, you can substitute your file for the ones that follow. The truth is, it doesn't matter if you have 100 columns or 2 columns, the process is the same. Larger datasets are only larger, not more complex.

If you don't have a CSV file handy, you can copy the next code snippet and save it as a plain text file named *sandwich.csv* in the `kite-tools/target` directory.

```
name, description
Reuben, Pastrami and sauerkraut on toasted rye with Russian dressing.
PBJ, Peanut butter and grape jelly on white bread.
```
#Infer the Schema

All right. Now we get to use the CLI. Start by inferring an Avro schema file from the *sandwich.csv* file you just created. Enter the following command from the `kite-tools/target` directory. This command creates an Avro schema file named sandwich.avsc with the class name Sandwich based on the headings and data in *sandwich.csv*.

`dataset csv-schema sandwich.csv --class Sandwich -o sandwich.avsc`
