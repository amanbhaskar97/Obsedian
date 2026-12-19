## Brokers
Brokers are just individual servers(physical or virtual).
Each broker is responsible for storing data and serving clients.
The more brokers we have, the more data we can store and the more clients we can serve.

## Partitions
Each broker have a number of partitions.
Each partition is an ordered, immutable sequence of messages that is continually appended to -- think of it as a log file.
Partitions are the way by which kafka scales as they allow for messages to be consumed in parallel.

## Topics
It is a logical group of partitioning.
We publish and subscribe to data in topics.
When we publish a message we publish it to topic and when we consume a message, we consume it from topic.
Topics can be multiple producer.