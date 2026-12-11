# real-time-market-data-aggregator

A real-time market data aggregator built with Spring Boot, Apache Kafka, Kafka Streams, and MongoDB.  
This project simulates live stock tick data, processes it in-flight using Kafka Streams to compute indicators like RSI, stores results in MongoDB, and uses MongoDB aggregation pipelines to analyze historical trends.

This is the completed app from the tutorial:  
[Building a Real-Time Market Data Aggregator with Kafka and MongoDB](https://dev.to/mongodb/building-a-real-time-market-data-aggregator-with-kafka-and-mongodb-27ag)

---

## What this app does

End-to-end pipeline:

1. Simulate live market tick data and publish it to Kafka.
2. Process the stream using Kafka Streams (for example, computing RSI).
3. Persist both raw and derived data into MongoDB.
4. Query historical data using MongoDB aggregation pipelines for analytics.

---

## Tech stack

- Java 21
- Spring Boot
- Spring for Apache Kafka
- Kafka Streams
- MongoDB Atlas (or local MongoDB)

---

## Prerequisites

- Java 21+
- Maven 3.9+
- Kafka 3.5+ (local install or Docker)
- MongoDB Atlas cluster (M0 works) or local MongoDB
  * Register for a free [MongoDB Atlas account](https://www.mongodb.com/products/platform/atlas-database): A cloud-based MongoDB account for creating your database and managing data.
  * Or [create an Atlas Ephemeral Cluster](https://www.mongodb.com/docs/atlas/tutorial/create-ephemeral-cluster/), a temporary Atlas Free cluster that you can claim within 7 days to convert into a standard Free cluster.


---

## Configuration

Update `src/main/resources/application.properties` with your MongoDB connection string and database name:

```properties
spring.data.mongodb.uri=<YOUR_MONGODB_CONNECTION_STRING>
spring.data.mongodb.database=<YOUR_DATABASE_NAME>
````

Kafka broker (default local):

```properties
spring.kafka.bootstrap-servers=localhost:9092
```

---

## Running Kafka

Create and start Kafka using whatever setup you prefer (local install or Docker).
Once Kafka is running, create the required topic(s) used by the app.

Example:

```bash
bin/kafka-topics.sh --create \
  --topic market-data \
  --bootstrap-server localhost:9092 \
  --partitions 1 \
  --replication-factor 1
```

If your app uses different topic names, update them accordingly.

---

## Run the application

From the project root:

```bash
mvn clean spring-boot:run
```

You should see logs indicating:

* simulated market data is being produced
* Kafka Streams is processing events
* computed indicators are being written to MongoDB

---

## Data model (high level)

You can expect documents representing:

* raw tick data (symbol, price, timestamp)
* derived indicator values (for example RSI windows)

Exact fields depend on the implementation in the tutorial.

---

## Notes on scaling

This demo is intentionally simple and designed to show the full loop:

Kafka -> Kafka Streams -> MongoDB

For production-like workloads, you would typically:

* increase topic partitions for parallelism
* tune Kafka Streams state stores and commit intervals
* use MongoDB indexes appropriate for query patterns
* consider time series collections if you are not using Search indexes
