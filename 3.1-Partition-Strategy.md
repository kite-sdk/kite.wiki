Partition strategies configure how kite will logically divide your dataset. Good partitioning enhances performance by making it easier to look in the correct places (and more importantly, to avoid looking in places where the data is not likely to be found). For example, if you partition a database by Year and Month, then send a query to locate data from February 2012, the system knows to only search for records in the partition for February in the year 2012: it doesn't have to search any other year, or any other month in the same year. This can lead to great improvements in performance.

A partition strategy can be defined using JSON notation.

Partition strategies have the following traits:
* Each must be defined in a valid JSON file.
* Each is created from a list of partition definitions.
* Each partition must define a source and a type, but the name is optional (if you do not define a name explicitly, it is given a generic name at configuration time).
* Valid types are
  * `year`
  * `month`
  * `day`
  * `hour`
  * `minute`
  * `identity`
  * `hash`

<blockquote>
*Hash also requires an integer, representing the number of partitions into which the field entries should be distributed.
</blockquote>

You can create a partition strategy by hand, but it's usually easier to use the CLI to create the definition in valid JSON format and check it against your schema, then edit it if needed.

If you write your own field definition with _source_ and _type_, the system fills in the _name_ automatically. If you change the default name, the system internally still uses the original name of the field when the partition strategy was created to maintain consistency.
