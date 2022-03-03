# Introduction

This page explains the code/config changes required to use OpenSearch (instead of Elasticsearch) with security enabled.

The code/config changes are required in following repositories.
1. https://github.com/NASA-PDS/registry-harvest-service
2. https://github.com/NASA-PDS/registry-loader
3. https://github.com/NASA-PDS/registry

# Registry Harvest Service

Update the `curl` command in `docker/entrypoint.sh` file as follows (with options to pass user name and password)

```bash

echo "Waiting for Elasticsearch registry path to be available..."  1>&2
# TODO Warning: Use the default username and password only for testing purposes in local setup
while [[ "$(curl -s -o /dev/null -w ''%{http_code}'' "${ES_URL}"/registry  -u 'admin:admin' --insecure)" != "200" ]]; do
  sleep 1
done

```

# Registry Loader

1. Update the `registry-manager load-data` command in the `docker/entrypoint.sh` to pass `-auth /etc/es-auth.cfg`.

```bash

# Load data into Elasticsearch
echo "Loading harvested data into Elasticsearch ..." 1>&2
registry-manager load-data -dir /tmp/harvest/out/ -es "$ES_URL" -force -auth /etc/es-auth.cfg

```

2. Update the `docker/test/cfg/harvest-test-config.xml` to pass `auth="/etc/es-auth.cfg"` to registry

```xml
<?xml version="1.0" encoding="UTF-8"?>
<harvest nodeName="PDS_ENG">
  <directories>
    <path>/data</path>
  </directories>
  <registry url="https://elasticsearch:9200" index="registry" auth="/etc/es-auth.cfg" />
  <autogenFields/>
</harvest>
```


# Registry
 
1. Update following variables in `docker/.env`.

```bash
# Docker image of Elasticsearch/OpenSearch
ES_IMAGE=opensearchproject/opensearch:1.1.0

# Elasticsearch URL (the host name is the Elasticsearch service name specified in the docker compose)
ES_URL=https://elasticsearch:9200
```


2. Add a directory to keep certificates as `docker/certs` and create following files in the directory. This file can be used to generate self signed certificate in `docker/certs/` directory.

`docker/certs/generate-certs.sh`
```bash gene
#!/bin/sh

# ----------------------------------------------------------------------------------------------------------------
#
# This script is used to generate certificates required to enable https in OpenSearch. Please note that the
# CN=elasticsearch should match with the hostname of the OpenSearch/Elasticsearch.
#
# Read more information at: https://opensearch.org/docs/latest/security-plugin/configuration/generate-certificates/
#
# ----------------------------------------------------------------------------------------------------------------

# Root CA
openssl genrsa -out root-ca-key.pem 2048
openssl req -new -x509 -sha256 -key root-ca-key.pem -subj "/C=CA/ST=CALIFORNIA/L=LA/O=ORG/OU=PDS/CN=elasticsearch" -out root-ca.pem -days 730

# Node cert 1
openssl genrsa -out node1-key-temp.pem 2048
openssl pkcs8 -inform PEM -outform PEM -in node1-key-temp.pem -topk8 -nocrypt -v1 PBE-SHA1-3DES -out node1-key.pem
openssl req -new -key node1-key.pem -subj "/C=CA/ST=CALIFORNIA/L=LA/O=ORG/OU=PDS/CN=elasticsearch" -out node1.csr
openssl x509 -req -in node1.csr -CA root-ca.pem -CAkey root-ca-key.pem -CAcreateserial -sha256 -out node1.pem -days 730

# Cleanup
rm node1-key-temp.pem
rm node1.csr

```


`docker/certs/.gitignore`
```bash
# Ignore everything in this directory
*
# Except following files
!.gitignore
!generate-certs.sh
```

3. Update following properties in `docker/default-config/application.properties`.

```properties
elasticSearch.username=admin
elasticSearch.password=admin
elasticSearch.ssl=true
```

4. Add new file `docker/default-config/es-auth.cfg`.

```properties
trust.self-signed = true
# TODO Warning: Use the default username and password only for testing purposes in local setup
user = admin
password = admin 
```

