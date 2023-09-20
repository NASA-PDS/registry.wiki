The postman test collection is automatically used in the PDS Registry integration tests run in the docker compose configuration.

If you want to manually run the test and update them proceed as follow:


0. Prerequisite: install Postman desktop application, see https://learning.postman.com/docs/getting-started/installation/installation-and-updates/

1. Clone the repository

2. Import the collection found in `./docker/postman/postman_collection.json` (File > Import)

3. If necessary, update the environment to set a `baseUrl` which matches the API you want to test, for example with the docker compose local deployment, for example `https://localhost:8443/api/search/`

<img width="925" alt="image" src="https://github.com/NASA-PDS/registry/assets/60993872/688f9530-636e-486c-8587-7531bf5c5696">

4. Run the full collection, by clicking "..." next to the collection, 

<img width="737" alt="image" src="https://github.com/NASA-PDS/registry/assets/60993872/fdb7cc4b-199d-4747-ad09-107784692c4f">



**To Be Completed**

