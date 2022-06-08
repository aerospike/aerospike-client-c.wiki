
# Getting Started

:::caution
Aerospike deprecated our C libevent Client Library. Please use the standard **[C Client](https://download.aerospike.com/download/client/c/)**, which supports asynchronous programming models.
:::

## Build Client

Download and build the Aerospike libevent client library. The download package includes source code, header files, example files, and other resources.

#### [Build libevent Client Library](/client/libevent/build/overview)

---

## Set Up Server

#### [Install the Aerospike server.](https://aerospike.com/enterprise/download/server)

---

## Run Examples

Run the examples. In the various examples directories at the top of each main.c, there is a description of the test.

---

## Begin Developing

Read the following topics to understand how to:
- Use the event base and threads to interact with the Aerospike libevent client
- Connect to an Aerospike cluster
- Read and write a single record

#### [libevent Client Library](/usage/eventbase)