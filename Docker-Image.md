## Building and Uploading the Docker Image

In the ``scylla.git`` repository, run the following commands:

```
export version=<version> # e.g. 0.13.1
cd dist/docker
docker build -t scylladb/scylla:$version .
docker login
docker push scylladb/scylla:$version
docker tag scylladb/scylla:$version scylladb/scylla:latest
docker push scylladb/scylla:latest
```