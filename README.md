## Workshop Module 6 | Batch processing

<b> Module 6 Homework </b>

In this homework we'll put what we learned about Spark in practice.

For this homework we will be using the Yellow 2025-11 data from the official website:

    wget https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2025-11.parquet

<b> Question 1: Install Spark and PySpark </b>

- Install Spark
- Run PySpark
- Create a local spark session
- Execute spark.version.

What's the output?:

    Answer: 4.1.1

<b> Question 2: Yellow November 2025 </b>

Read the November 2025 Yellow into a Spark Dataframe.

Repartition the Dataframe to 4 partitions and save it to parquet.

What is the average size of the Parquet (ending with .parquet extension) Files that were created (in MB)? Select the answer which most closely matches.

    Answer: 25 MB

<b> Question 3: Count records </b>

How many taxi trips were there on the 15th of November?

Consider only trips that started on the 15th of November.

    Answer: 162,604 records

<b> Question 4: Longest trip </b>

What is the length of the longest trip in the dataset in hours?

    Answer: 90.6 hrs

<b> Question 5: User Interface </b>

Spark's User Interface which shows the application's dashboard runs on which local port?

    Answer: port 4040

<b> Question 6: Least frequent pickup location zone </b>

Load the zone lookup data into a temp view in Spark:

    wget https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv

Using the zone lookup data and the Yellow November 2025 data, what is the name of the LEAST frequent pickup location Zone?

    Answer: Governor's Island/Ellis Island/Liberty Island