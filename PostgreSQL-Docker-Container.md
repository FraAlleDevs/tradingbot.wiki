# PostgreSQL with automated data import from CSV

This setup uses docker compose to automate the setup and populating of the database. 

In order to get the database populated with the historical bitcoin data you will need to add the (modified) `btcusd_1-min_data.csv` file to the `/data/docker-files/dataset/` directory. The startupSQL.sql file will then use it to populate the database. 

If everything went well you can cd into `/data/docker-files`, where you can run the command:
```
docker-compose -f compose.yaml up -d 
```

This will setup the container for you to run on `port 5432`. 

### Accessing the docker container directly

If you want to enter the docker container to access the DB directly run:
```
docker exec -it {CONTAINER ID} psql -U root bitcoin_db
``` 

P.S you can get the CONTAINER ID by running `docker ps`
 

