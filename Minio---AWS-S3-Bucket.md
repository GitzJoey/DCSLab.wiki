MinIO offers high-performance, S3 compatible object storage. Native to Kubernetes, MinIO is the only object storage suite available on every public cloud, every Kubernetes distribution, the private cloud and the edge. MinIO is software-defined and is 100% open source under GNU AGPL v3.

# Docker/PodMan Installation
  * Repo
    ```
    quay.io/minio/minio
    ```
  * Settings
    ```
    Command
    server /data --console-address ":9001"

    Port Mapping
    9000:9000
    9001:9001

    Environment variables
    MINIO_ROOT_USER=<root>
    MINIO_ROOT_PASSWORD=<password>
    MINIO_ACCESS_KEY=<random key>
    MINIO_SECRET_KEY=<more random and secret key>
    
    ```
  * Management
    ```
    http://<ip-address>:9001
    
    1. Set region to ~~ap-southeast-1~~ 
    2. Create bucket
    ```