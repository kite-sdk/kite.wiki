Download the Kite dataset tool:

    curl http://central.maven.org/maven2/org/kitesdk/kite-tools/0.15.0/kite-tools-0.15.0-binary.jar -o dataset
    chmod +x dataset

Download the sample data:

    wget --http-user=kite --http-password=kite http://bits.cloudera.com/10c0b54d/ml-100k.tar.gz
    tar -zxf ml-100k.tar.gz

Infer the schema for movie records from the sample data:

    ./dataset csv-schema ml-100k/u.item --delimiter '|' --class org.kitesdk.examples.data.Movie -o movie.avsc

Infer the schema for rating records from the sample data:

    ./dataset csv-schema ml-100k/u.data --class org.kitesdk.examples.data.Rating -o rating.avsc

Since we'll be partitioning on some of the columns later, we need to update our automatically generated schema to change all of the fields to be non-null:

    sed -iorig -e 's/\[ "null", "long" \]/"long"/' rating.avsc

Now we can create the movies dataset:

    ./dataset create movies -s movie.avsc

We can also import the sample data into our new dataset:

    ./dataset csv-import --delimiter '|' ml-100k/u.item movies

We want to partition the rating data, so lets create a partifion configuraiton:

    ./dataset partition-config timestamp:year timestamp:month timestamp:day -s rating.avsc -o rating-part.json
    ./dataset create ratings -s rating.avsc -p rating-part.json
    hdfs dfs -put ml-100k/u.data
    ./dataset csv-import hdfs://joey-cdh51/user/joey/u.data ratings

    ./dataset show movies
    ./dataset show ratings

    ./dataset partition-config userId:copy movieId:copy -s rating.avsc -o rating-hbase-part.json
    ./dataset create-column-mapping userId:key movieId:key rating:f timestamp:f -s rating.avsc -p rating-hbase-part.json -o rating-mapping.json
    ./dataset create dataset:hbase:joey-cdh51/ratings -s rating.avsc -p rating-hbase-part.json -m rating-mapping.json

    ./dataset csv-import hdfs://joey-cdh51/user/joey/u.data dataset:hbase:joey-cdh51/ratings
    ./dataset show "view:hbase:joey-cdh51/ratings?userId=196&movieId=242"