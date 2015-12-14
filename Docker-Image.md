## Building and Uploading the Docker Image

In the ``scylla.git``r repository, run the following commands:

```
cd dist/docker
docker build -t scylladb/scylla:0.13.1 .
docker login
docker push scylladb/scylla:0.13.1
```