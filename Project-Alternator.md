[Alternator](https://www.scylladb.com/alternator/) is an open-source project for an Amazon DynamoDB™-compatible API. Alternator runs within Scylla. Enabling it is as simple as editing the yaml configuration. Existing DynamoDB clients would simply be pointed at the Scylla cluster. No other client coding is required.

### Resources
- [Project Alternator](https://www.scylladb.com/alternator/) - Home page and high-level description
- [Getting Started](https://github.com/scylladb/scylla/blob/alternator-preview/docs/alternator/getting-started.md) - From installation to running simple scripts
- [AWS DynamoDB compatibility](https://github.com/scylladb/scylla/blob/alternator-preview/docs/alternator/alternator.md#current-compatibility-with-dynamodb) - List of features currently implemented in Project Alternator. 
- [Design and implementation](https://github.com/scylladb/scylla/blob/alternator-preview/docs/alternator/alternator.md#alternator-design-and-implementation) - Detailed design considerations and implementation descriptions.
- [[Alternator Monitoring]] - using [Scylla Monitoring Stack](https://docs.scylladb.com/operating-scylla/monitoring/) to watch your cluster's performance and uptime.

### Blogs
- [Scylla Alternator: The Open Source DynamoDB-compatible API](https://www.scylladb.com/2019/09/11/scylla-alternator-the-open-source-dynamodb-compatible-api/), 11 Sep 2019

### Examples
- [Tic Tac Toe](https://github.com/scylladb/scylla/blob/alternator-preview/docs/alternator/getting-started.md#testing-scyllas-dynamodb-api-support) - Demo app (from the Getting Started guide)
- [[Working With Scylla DynamoDB compatible API from an AWS Lambda Function]] - An example of a serverless implementation
- [[Work with Alternator and AWS CLI]] - Managing Scylla using the [AWS unified command line tools](https://aws.amazon.com/cli/).
- [Testing Alternator with YCSB](https://github.com/scylladb/scylla/wiki/Alternator-results) - An update of our [Scylla vs. DynamoDB Benchmark](https://www.scylladb.com/2018/12/13/scylla-vs-amazon-dynamodb/)