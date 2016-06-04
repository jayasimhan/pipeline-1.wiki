## Overall Pipeline Architecture
![Pipeline Architecture Overview](http://pipeline.io/images/architecture-overview-with-nifi-768x562.png)
## What are we doing in this workshop

### Step 1
1. user selects a list of people We write it into the database(Cassandra)

[End user app (http://mypipe)](http://mypipe)

https://github.com/jayasimhan/pipeline/blob/master/myapps/spark/streaming/src/main/scala/com/advancedspark/streaming/rating/store/KafkaCassandra.scala

Get things out of Spark streaming as soon as possible. Get them into a real database. Do your aggregations there. Not on the streams.


## Workshop Architecture
![Workshop Architecture Overview](http://pipeline.io/images/architecture-overview-mapped-to-code-768x562.png)