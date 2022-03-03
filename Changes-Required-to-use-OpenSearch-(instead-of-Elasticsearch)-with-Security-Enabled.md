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



